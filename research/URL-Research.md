# SafeSurf : URL Module Research

**Research on:** How can SafeSurf warn users about harmful links without flagging every long or unfamiliar URL?

## 1. Public dataset comparison

A *legitimate* URL leads to a genuine page. A *phishing* URL imitates a trusted party to steal information. *Malicious* is the wider term and includes malware and defacement.

| Dataset | Published size and labels | Licence | Limitations and proposed use |
|---|---|---|---|
| [PhiUSIIL][1] (UCI) | 235,795: 134,850 legitimate (label 1), 100,945 phishing (label 0) | CC BY 4.0 on UCI; a [Kaggle copy][2] states CC BY-NC-SA 4.0 | Fixed snapshot. Some features need webpage content. Main experiment. |
| [ISCX-URL2016][3] (University of New Brunswick) | About 35,300 benign, 12,000 spam, 10,000 phishing, 11,500 malware, 45,450 defacement | To be confirmed | Collected in 2016. Separate check on attack types. |
| [PhishTank][4] | Changing feed of phishing URLs | To be confirmed | No legitimate class. New registration is [reported closed][5]. Possible later test source. |

A [public project][6] reports near-perfect accuracy on PhiUSIIL. This may mean the data is unusually easy to separate, so the result should not be expected on real links.

## 2. URL features

The examples below are invented and use reserved example domains or addresses.

| Feature | Example | Why it may help | Why it is not proof |
|---|---|---|---|
| Length | A very long path before the page name | Can hide the important part | Genuine tracking links are long |
| `@` symbol | `http://bank.example@other.example` | The real host comes after `@` | `@` can appear harmlessly in a path or query |
| IP address as host | `http://192.0.2.10/login` | Hides the organisation's name | Internal systems use IP addresses |
| Subdomains | `bank.example.other.example` | A trusted name is placed first | Large services use subdomains |
| Keywords | `/verify-account` | Suggests urgency or login | Genuine sites use the same words |
| HTTPS | `https://` | Shows an encrypted connection | Phishing sites can use it too |
| Domain age | Recently registered | New domains may be riskier | New genuine sites exist; needs a lookup |

## 3. How the proposed model would work

### Preprocessing

1. Reject empty or invalid input.
2. Split the URL into scheme, host, path and query without opening it.
3. Remove duplicate URLs, and keep URLs from one domain in the same data split.
4. Calculate the same features for training, testing and user input.

### Algorithms

**Logistic Regression** gives each feature a weight, adds the weighted values and converts the total into a score from 0 to 1. It is the simple, explainable baseline.

**Random Forest** combines the votes of many decision trees. It can learn combinations of features but is harder to explain.

For **Why flagged**, SafeSurf would list the features that pushed the score up the most. These explain the model's decision, not the site owner's intent.

### Class imbalance

PhiUSIIL is about 57.2% legitimate and 42.8% phishing, a mild imbalance. A system that always answers "legitimate" would be about 57.2% accurate and catch no phishing URLs. This is arithmetic from the published counts, not an experimental result.

Compare ordinary and class-weighted models. Keep test proportions close to the source. If oversampling such as SMOTE is tried, apply it to training data only.

### Safe, Suspicious and Scam

The dataset has two labels. The model's phishing score would be divided into three risk bands: low (Safe), middle (Suspicious) and high (Scam). The two cutoffs will be chosen on validation data by examining missed phishing URLs and false alarms.

## 4. Existing solutions and SafeSurf's role

| Solution | How it works | Difference for SafeSurf |
|---|---|---|
| [Google Safe Browsing][7] | Checks URLs against Google's lists of unsafe resources; API is for non-commercial use | SafeSurf would explain which URL features raised concern |
| VirusTotal | Combines results from many security engines | SafeSurf would give one simple explanation |
| [urlscan.io][8] | Visits and analyses a page; public scans are visible to others | SafeSurf's first version would not open the link |

SafeSurf is a student project. No claim is made that it is more accurate than these services.

## 5. Privacy and disclaimer

Do not store full URLs by default, since query strings can contain personal tokens. Disable request-body logging and ask consent before sending a URL to an outside service.

