# SafeSurf: System Design and Technology Research

## 1. About the Project

Every day, people receive links and SMS messages that look completely genuine on the surface but turn out to be scams. SafeSurf is designed to give users a quick, reliable way to double-check a suspicious link or text message before clicking or replying.

Once pasted in, the tool analyzes the input and returns a clear verdict — **Safe, Suspicious, or Scam** — along with a short list of reasons explaining why. It will also include a dashboard where users can review past scans.

**Important Note:** A "Safe" verdict does not guarantee that a link or message is 100% risk-free. It simply means our models did not detect any strong warning signs.

To keep the first version focused and achievable, the initial scope will be limited to English-language messages and analyzing only the text of a URL. More advanced features — such as checking domain age, supporting Indian regional languages, or safely inspecting live web pages — can be added in later iterations.

---

## 2. Technologies We Will Use

### React.js (Frontend)

Powers the web interface. Because we need distinct UI pieces — an input box, a verdict card, and a history dashboard — React lets us build and manage each one as a clean, reusable component. We will use Vite for fast development.

### HTML, CSS, and JavaScript

The core building blocks underneath React. We will use JSX (HTML-like syntax) for structure, CSS for layout and color-coded verdicts, and JavaScript to handle user actions and communicate with the backend.

### Python (Backend & Machine Learning)

Handles both our server logic and our machine learning models. Since almost all standard ML libraries live in Python, using it for the backend means we do not have to juggle two different languages.

### Flask

Acts as the bridge between the React website and our Python models. It receives requests from the frontend, routes them to the right model, and sends the results back.

### Scikit-learn

Used to train, evaluate, and export our machine learning models. By saving trained models to disk and loading them on startup, we avoid retraining on every scan.

### SQLite

Stores our scan history in a single lightweight file. It requires zero database server setup, which makes it ideal for a project of this size.

### Chart.js

Renders the dashboard visualizations, such as a breakdown of how many scanned items were marked Safe, Suspicious, or Scam.

---

## 3. Why These Choices (and Not Others)

| Our Choice | Alternatives Considered | Why It Fits Best |
|---|---|---|
| React | Plain HTML & JavaScript | Vanilla JavaScript becomes difficult to maintain as the number of screens and interactive states grows. |
| Python | Node.js | Python has a much stronger ecosystem for machine learning, keeping backend and ML code unified. |
| Flask | Django, FastAPI | We only need a handful of API endpoints. Django is heavier than necessary; FastAPI would also work well, though Flask is simpler to get started with. |
| Scikit-learn | TensorFlow, PyTorch | Traditional ML models are plenty for version one — we do not need the complexity or compute overhead of deep learning yet. |
| SQLite | MySQL, PostgreSQL | No separate database server needs to be installed, configured, or maintained. |
| Chart.js | D3.js, Recharts | Straightforward charts are all we need, and D3.js has a much steeper learning curve. |

---

## 4. Preliminary System Architecture

Rather than a single monolithic app, SafeSurf is split into three clean layers that pass data back and forth:

### System Architecture Diagram

```text
                        ┌──────────────────────┐
                        │         User         │
                        └──────────┬───────────┘
                                   │
┌──────────────────────────────────┼───────────────────────────────────┐
│ FRONTEND                         ▼                                   │
│           ┌─────────────────────────────┐    ┌─────────────────────┐ │
│           │       React Website         ├───►│  Chart.js Dashboard │ │
│           │   (HTML, CSS, JavaScript)   │    └─────────────────────┘ │
│           └───────┬─────────────▲───────┘                            │
└───────────────────┼─────────────┼────────────────────────────────────┘
       JSON request │             │ JSON response
┌───────────────────┼─────────────┼────────────────────────────────────┐
│ BACKEND           ▼             │                                    │
│           ┌─────────────────────┴───────┐   save    ┌──────────────┐ │
│      ┌───►│     Flask API (Python)      ├──────────►│    SQLite    │ │
│      │    │   checks input and type     │◄──────────┤ scan history │ │
│      │    └───────┬─────────────┬───────┘  history, └──────────────┘ │
│      │            │             │           stats                    │
└──────┼────────────┼─────────────┼────────────────────────────────────┘
       │        URL │             │ SMS
result │            ▼             ▼
┌──────┼───────────────────────────────────────────────────────────────┐
│ ML   │    ┌─────────────────────┐  links in SMS  ┌─────────────────┐ │
│      │    │   URL Feature       │◄ ─ ─ ─ ─ ─ ─ ─ ┤   SMS TF-IDF    │ │
│      │    │   Extraction        │                │   Conversion    │ │
│      │    └──────────┬──────────┘                └────────┬────────┘ │
│      │               ▼                                    ▼          │
│      │    ┌─────────────────────┐                ┌─────────────────┐ │
│      │    │      URL Model      │                │    SMS Model    │ │
│      │    └──────────┬──────────┘                └────────┬────────┘ │
│      │               │                                    │          │
│      │               ▼                                    ▼          │
│      │    ┌────────────────────────────────────────────────────────┐ │
│      │    │              Verdict, Score, and Reasons               │ │
│      │    └────────────────────────────────────────────────────────┘ │
└──────┴───────────────────────────────────────────────────────────────┘
```

### Architecture Layers

| Layer | Components | Role in the System |
|---|---|---|
| Frontend | React website (HTML, CSS, JS) & Chart.js dashboard | Takes the URL or SMS input from the user, sends JSON requests to the backend, displays the verdict card, and visualizes scan statistics. |
| Backend | Flask API (Python) & SQLite database | Validates incoming requests, identifies whether the input is a URL or SMS, routes it to the appropriate ML module, saves the scan record, and serves history/stats back to React. |
| ML Models | URL pipeline (feature extraction + URL model) & SMS pipeline (TF-IDF + SMS model) | Analyzes the input and produces a verdict, confidence score, and human-readable reasons. If an SMS contains a link, that link is also passed through the URL pipeline before returning the final result to Flask. |

---

## 5. How the Frontend and Backend Communicate

Because React and Flask run as separate processes, they talk to each other over HTTP APIs using JSON payloads.

### API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/scan/url` | Analyze a submitted link |
| `POST` | `/api/scan/sms` | Analyze a submitted text message |
| `GET` | `/api/history` | Fetch recent scan records |
| `GET` | `/api/stats` | Fetch aggregated counts for dashboard charts |

### Sending Data to the Backend

When the user clicks Scan, React grabs the text from the input field and sends a `POST` request to the matching endpoint:

```javascript
const res = await fetch(`/api/scan/${type}`, { // type is "url" or "sms"
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ input: text })
});

const result = await res.json();
```

For example, checking a suspicious link sends the following JSON payload:

```json
{
  "input": "http://secure-login.example.com/verify"
}
```

### Returning Results to the Frontend

Flask processes the request and sends back a structured JSON response like this:

```json
{
  "verdict": "Suspicious",
  "score": 0.58,
  "reasons": [
    "No HTTPS",
    "Contains words like login and verify"
  ]
}
```

React stores this response in component state so the result card can render the verdict, score, and reasons.

If the user submits an empty or malformed input, Flask returns an error message and React displays that instead of a result card.

**Development Note:** Because React and Flask run on different local ports during development, browsers will block requests by default due to CORS (Cross-Origin Resource Sharing). We can resolve this using either a Vite proxy or the `Flask-CORS` extension.

---

## 6. Connecting the ML Models

We will organize the machine learning code into two dedicated Python modules — one for URLs and one for SMS messages.

Both models are trained ahead of time, saved to disk, and loaded once when the Flask server starts. Crucially, both modules will return the exact same output structure (`verdict`, `score`, and `reasons`) so the frontend only needs to handle one response format.

### Flask Route Integration

Here is a simplified look at how the Flask route ties everything together:

```python
# Each module loads its saved model once when Flask starts
import url_module, sms_module

MODULES = {"url": url_module, "sms": sms_module}

@app.post("/api/scan/<scan_type>")
def scan(scan_type):
    data = request.get_json(silent=True) or {}
    text = str(data.get("input", "")).strip()

    if scan_type not in MODULES or not text:
        return jsonify(error="Invalid input"), 400

    result = MODULES[scan_type].predict(text)  # returns verdict, score, reasons
    save_scan(scan_type, text, result)         # see Section 7
    return jsonify(result)
```

Inside `predict()`, the URL module extracts numerical features from the link, while the SMS module transforms the message text using TF-IDF before passing it to the classifier.

One critical detail to watch: URL features must be computed in the exact same way during both training and live inference to avoid silent bugs.

### Initial Score Thresholds

Below are our starting score thresholds for each verdict. We will fine-tune these numbers once we run real evaluations:

| Model | Safe | Suspicious | Scam |
|---|---|---|---|
| URL | Phishing score below 0.35 | 0.35 up to 0.70 | 0.70 or higher |
| SMS | Normal message score 0.65 or higher | Everything in between | SMS phishing score 0.70 or higher |

If an SMS message contains a link, we will scan that link through the URL module as well and display whichever verdict is more severe.

To generate the user-facing reasons:

- The URL module will flag straightforward indicators, such as using a raw IP address instead of a domain name, an `@` symbol, or excessive subdomains.
- The SMS module will highlight the specific words that pushed the score highest.

---

## 7. How SQLite Stores Scan History

All past scans live in a single table inside our SQLite database file.

### Database Table Structure

| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER` | Auto-incrementing unique identifier |
| `type` | `TEXT` | Either `url` or `sms` |
| `preview` | `TEXT` | Short, masked snippet of the submitted input |
| `verdict` | `TEXT` | `Safe`, `Suspicious`, or `Scam` |
| `score` | `REAL` | Numeric confidence score from the model |
| `reasons` | `TEXT` | List of explanation strings stored as JSON text |
| `created_at` | `TEXT` | UTC timestamp of when the scan occurred |

### Privacy Protection

To protect user privacy, we will never store full SMS messages.

Instead, we save only a brief preview with sensitive digits — like phone numbers and OTPs — masked out, and we strip query parameters (anything after `?`) from URLs.

After each scan, `save_scan()` builds the masked preview and inserts a new row using parameterized queries (`?` placeholders) so user input can never be executed as SQL.

### SQL Queries

The history and stats endpoints then query this table directly:

```sql
INSERT INTO scans (type, preview, verdict, score, reasons, created_at)
VALUES (?, ?, ?, ?, ?, datetime('now'));

SELECT * FROM scans ORDER BY id DESC LIMIT 50;

SELECT verdict, COUNT(*) FROM scans GROUP BY verdict;
```

---

## 8. End-to-End Workflow

The complete SafeSurf workflow follows these steps:

1. The user selects either URL or SMS and pastes the content into the input box.
2. React sends the text to the Flask backend as a JSON request.
3. Flask validates the input and passes it to the matching ML module.
4. The model computes a score, maps it to a verdict, and attaches the top reasons.
5. Flask saves a privacy-safe record to SQLite and returns the result to React, which displays it to the user.
6. The dashboard refreshes its charts using the updated scan history.

---

## 9. Datasets

| Dataset | Size | Notes |
|---|---|---|
| PhiUSIIL Phishing URL | 134,850 legitimate and 100,945 phishing URLs | Primary dataset for the URL model. Label `1` represents legitimate links and `0` represents phishing. |
| UCI SMS Spam Collection | 5,574 messages | Good for early SMS experiments, though it is older and only distinguishes spam from non-spam. |
| Mendeley SMS Phishing | 5,971 messages | Provides three distinct labels: normal, spam, and SMS phishing. |

### Dataset Considerations

**PhiUSIIL URL Dataset**

A key caveat with the URL dataset: Researchers who have examined PhiUSIIL noticed that its legitimate URLs are almost exclusively short homepages (such as `https://www.domain`).

Because of this, a model can score artificially high in testing while mistakenly flagging normal, longer web links as phishing.

We should verify this ourselves, mix in legitimate deep-path URLs from another source, and test on a separate set of real-world links.

**SMS Datasets**

Similarly, the public SMS datasets do not reflect many current Indian scam patterns.

To make our testing realistic, we can gather anonymized examples of fake KYC updates, UPI requests, and electricity bill warnings — making sure to:

- Strip all personal details.
- Deduplicate entries.
- Double-check the license terms of every dataset we use.

---

## 10. Models to Try

| Task | Model | Why We Are Testing It |
|---|---|---|
| URL | Logistic Regression | Simple, interpretable baseline to get up and running quickly. |
| URL | Random Forest | Strong comparison model capable of picking up more complex, non-linear patterns. |
| SMS | TF-IDF + Logistic Regression | Performs reliably on text data and makes it easy to surface the most influential words. |
| SMS | TF-IDF + Naive Bayes | Very fast to train and run, making it a great benchmark against Logistic Regression. |

### Model Evaluation

When evaluating these models, we should not rely on accuracy alone.

Tracking the following metrics will give us a much clearer picture of how many real scams slip through and how often safe items get wrongly flagged:

- **Precision**
- **Recall**
- **F1-score**

---

## 11. Technical Risks and Mitigations

| Risk | How We Will Handle It |
|---|---|
| A real scam is marked as Safe | Test thoroughly, calibrate our score thresholds carefully, and display a clear disclaimer on Safe results. |
| A legitimate message gets flagged | Use the middle "Suspicious" tier to avoid harsh false alarms, and test against everyday real-world examples. |
| URL dataset produces misleading accuracy | Audit the dataset for bias and supplement it with diverse, multi-path safe URLs. |
| Scam tactics evolve over time | Regularly test with fresh scam examples and retrain the models as needed. |
| Sensitive user data gets stored | Mask phone numbers and OTPs, strip URL query strings, and never save full message bodies. |
| Fetching a malicious link harms our server | Never open or crawl submitted URLs — analyze only the raw URL text. |
| Frontend and backend data formats drift apart | Agree on and lock down the exact JSON API contract before writing code. |
| Scope creep makes the project unmanageable | Build and polish the core version first before adding extra features. |

---

## 12. Reference Tools & Resources

The following technologies and tools are referenced in the SafeSurf system design:

1. React
2. Vite
3. Python
4. Flask
5. Flask-CORS
6. Scikit-learn
7. SQLite
8. Chart.js
