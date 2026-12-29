# SafeSurf | Week 1 SMS scam detection research

**Research question** — How can SafeSurf warn users about deceptive SMS messages without treating every promotion or genuine bank alert as fraud?

**Recommendation** — Use the UCI collection to establish a spam-filtering baseline. Use the Mishra and Soni dataset for the main phishing experiment because it separates ordinary spam from attempts to deceive users. Reserve the Indian synthetic collection for a separate language and context check. No model has been trained. All counts below come from publisher records.

## 1. Public dataset comparison

*Ham* means a legitimate message. *Spam* means unwanted messaging, which can include advertising. *Smishing* means phishing through SMS, such as tricking someone into sharing a password or making a payment.

| Dataset and source | Published size and labels | Licence | Limitations and proposed use |
|---|---|---|---|
| [UCI SMS Spam Collection][1] · Grumbletext reports, Singapore student messages, UK research and an earlier SMS corpus | 5,574 listed by UCI · ham / spam | CC BY 4.0 | Older, largely English messages. The spam label does not identify fraud separately. Use as a baseline and verify row counts when importing. |
| [Mishra & Soni, Mendeley Data v1][2] · online text and messages transcribed from images | 5,971 · 4,844 ham, 489 spam, 638 smishing | CC BY 4.0 | Image transcription can introduce mistakes. The authors credit earlier collections, so check for overlap with UCI. Best fit for distinguishing promotions from phishing. |
| [Ridham115, Indian Scam SMS Synthetic Audited][3] · AI-generated SMS and WhatsApp-style messages | 1,580 · 797 scam, 783 safe | CC BY 4.0, with additional provider terms flagged by the author | Includes Hindi, Hinglish and Indian English. Generated wording, mixed channels and near-equal classes limit real-world conclusions. Use for separate stress tests. |

For reuse, credit the authors, link the [licence][4] and record any changes. Check the Indian collection’s generator-specific terms before using its rows. Record the dataset version, original counts, exclusions and final counts separately.

## 2. Indian SMS availability and gaps

The Indian collection includes fake KYC requests, courier fees, loan offers, job offers and genuine-looking counterparts. Its documented languages do not include Gujarati. The Department of Telecommunications also describes KYC expiry and impersonation reports through [Chakshu][5]. The service is a reporting channel. Its public description does not offer a labelled download of submitted messages.

**Evidence gap** — None of the three sources establishes how well a model works on current, real Indian SMS traffic. In particular, the proportion of scams in a synthetic collection cannot tell us how frequently people receive scams.

For a later India-focused review, pair each risky situation with a similar legitimate one. These are invented test ideas, not collected messages.

| Scenario | Lower-risk example | Higher-risk example | What to check |
|---|---|---|---|
| OTP | “Never share your OTP with anyone.” | “Reply with your OTP to keep your account active.” | Understand the difference between a warning and a request. |
| UPI | “Payment received. Check your transaction history.” | “Enter your UPI PIN to receive your refund.” | Identify the action requested, even without a link. |
| Hinglish KYC | “KYC complete hai. Koi action zaroori nahi.” | “KYC abhi update karo warna account band hoga. Link kholo.” | Recognise pressure and a link request without flagging every mention of KYC. |

Add Gujarati and Roman-script Gujarati examples with fluent reviewers. Keep invented examples separate from real data. For any voluntary contributions, obtain permission, remove identifiers before review and have two people independently label each message. Set disagreements aside for review. Keep raw SMS, OTPs, phone numbers and payment identifiers out of GitHub, logs and scan history.

## 3. How the proposed model would work

### Text preprocessing

1. Reject empty input. Preserve the original script, normalise spacing and lowercase English text. Keep words such as “never” and “not” because they can reverse the meaning.
2. Replace private values with categories such as PHONE, AMOUNT and LINK. Preserve whether a link was present without opening it. Retain useful signals such as ₹ and repeated punctuation as separate features if needed.
3. Group duplicate and near-identical templates before splitting the data. Keep each group in one split so the test does not reward memorising a template.
4. Learn the vocabulary and word weights only from training messages. Apply the same transformations to validation, test and future user messages.

### TF-IDF

[Term frequency–inverse document frequency][6] turns a message into a list of numbers. A term gains weight when it occurs in the message and loses weight when it appears across many messages. A high weight means the term is distinctive, not necessarily dangerous.

Start with single words and two-word phrases. “Share OTP” and “never share” provide different clues. Later compare short character sequences to handle spellings such as “karo” and “kro”. Check that tokenisation preserves Hindi and Gujarati characters.

### Logistic Regression

[Logistic Regression][7] learns a weight for each feature. It multiplies each feature value by its weight, adds the results and a baseline value, then converts the total into a score between 0 and 1 for a binary task. Training examples determine which phrases raise or lower that score.

For **Why flagged**, show the phrases that contributed most to this message’s score, using each feature value multiplied by its learned weight. Avoid showing private values. A phrase explains the model’s decision but cannot prove the sender’s intent.

### Class imbalance

In the Mendeley collection, only 638 of 5,971 messages are labelled smishing, about **10.7%**. A system that always predicts “not smishing” would achieve **89.3% accuracy while missing every phishing message**. This is arithmetic from the published labels, not an experimental result.

Compare ordinary Logistic Regression with a class-weighted version that penalises missed minority examples more heavily. Keep validation and test proportions close to the source distribution. If oversampling is tried, apply it only to training data.

## 4. Existing solutions and SafeSurf’s role

| Solution | How it works | Practical difference for SafeSurf |
|---|---|---|
| [Google Messages][8] | Uses on-device models for spam patterns and can check links with Google. Suspected messages may be filtered automatically. | SafeSurf would let users paste one message for review without granting inbox access. The web service must explain that Flask receives the text. |
| [Airtel Spam Fighting Network][9] | Provides network-level warnings for suspected spam calls and SMS to Airtel customers. | SafeSurf could work across carriers but would lack network-level sender signals. It cannot intercept incoming SMS. |

SafeSurf’s proposed contribution is an on-demand explanation of the wording, a suggested next action and a visible uncertainty warning. These are design goals. No comparative accuracy or superiority claim is supported by this review.

## 5. Recommendations for the next review

1. **Agree on the prediction target.** For the first experiment, distinguish smishing from ham and ordinary spam using Mendeley. Review ambiguous spam examples first. Evaluate UCI spam detection separately. Do not relabel all UCI spam as fraud.
2. **Define three display outcomes.** Use Safe for low estimated risk, Suspicious for the middle range and Scam for high estimated risk. Select two cutoffs on validation data by examining missed scams and false alarms. These are risk bands, not three independently verified training labels. Unsupported language or insufficient text should trigger an explicit warning instead of a Safe verdict.
3. **Test fairly.** Compare Logistic Regression and Random Forest on the same split. Report precision (how many flagged scams were correct), recall (how many actual scams were caught), F1 (their harmonic mean) and a confusion matrix. Count scams shown as Safe and legitimate messages shown as Scam separately. Report the proportion marked Suspicious. Check calibration before displaying percentages.
4. **Report India-specific results separately.** Break down errors by language and scenario. State clearly which examples are synthetic. Seek permissioned real SMS before making claims about Indian users.
5. **Minimise stored data.** Store only scan type, verdict and a coarse timestamp for dashboard counts. Disable request-body logging. Display the following guidance alongside the verdict.

> SafeSurf estimates risk from message wording. It cannot verify the sender. A Safe result does not guarantee authenticity. Verify unexpected requests through the organisation’s official app or a trusted contact number.

[1]: https://archive.ics.uci.edu/dataset/228/sms+spam+collection
[2]: https://data.mendeley.com/datasets/f45bkkt8pr/1
[3]: https://huggingface.co/datasets/Ridham115/indian-scam-sms-synthetic-audited/blob/main/README.md
[4]: https://creativecommons.org/licenses/by/4.0/
[5]: https://sancharsaathi.gov.in/SancharSaathiDocuments/ImportantDocuments/DoT%20Press%20Release-%20Hon%27ble%20Union%20Minister%20of%20Communications%20Shri%20Ashwini%20Vaishnaw%20launches%20Digital%20Intelligence%20Platform%20%26%20Chakshu%20Module%20on%20Sanchar%20Saathi%20-%2004.03.2024.pdf
[6]: https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html
[7]: https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html
[8]: https://support.google.com/messages/answer/9327903?hl=en
[9]: https://airtelcms.airtel.in/spam-fighting-network/
