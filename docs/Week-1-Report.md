# WEEK 1 – PROJECT BASELINE REPORT

## SafeSurf: An Explainable Machine Learning System for Malicious URL and SMS Scam Detection

**Project ID:** PRJ_IT_4_2027_2

**Major Domain:** Cybersecurity / Blockchain

**Project Category:** Software

**Academic Year:** 2026–2027

---

# 1. Cover Page and Team Details

## Project Details

| Particular | Details |
|---|---|
| Project Title | SafeSurf: An Explainable Machine Learning System for Malicious URL and SMS Scam Detection |
| Project ID | PRJ_IT_4_2027_2 |
| Major Domain | Cybersecurity / Blockchain |
| Project Category | Software |
| Academic Year | 2026–2027 |

## Team Details

| No. | Team Member | Responsibility |
|---|---|---|
| 1 | Krisha Kakaniya | Project Coordinator and Documentation |
| 2 | Nupur Padaria | URL Detection Module |
| 3 | Kikani Manav Kishorbhai | SMS Detection Module |
| 4 | Kotak Bansi Rajiv | System Architecture and Backend Integration |

---

# 2. Project Introduction

SafeSurf is a proposed explainable machine learning-based application designed to identify potentially malicious URLs and deceptive SMS messages.

With the increasing use of online services, digital payments and mobile communication, users may receive suspicious links and misleading messages intended to steal personal information, financial details or account credentials.

SafeSurf aims to provide a simple web-based platform where users can manually enter a URL or SMS message and receive an estimated risk classification.

The system will use separate machine learning modules to analyse URL characteristics and SMS text. It will display one of three proposed outcomes: Safe, Suspicious or Scam, along with explanations of the factors contributing to the prediction and suitable safety recommendations.

The application will also include a dashboard to present permitted scan-history information and statistics.

The project aims to make basic cyber-threat awareness more accessible through an understandable and user-friendly interface.

---

# 3. Background and Problem Statement

## 3.1 Background

Phishing websites and SMS-based scams are common cybersecurity concerns. Attackers may create misleading URLs that resemble trusted websites or send deceptive messages that create urgency and encourage users to share confidential information.

Traditional users may find it difficult to identify such threats because suspicious messages and links can appear similar to genuine communication.

Machine learning techniques can help analyse patterns in URLs and message content to estimate potential risks.

## 3.2 Problem Statement

Users often face difficulty distinguishing genuine URLs and SMS messages from potentially harmful ones. Existing security solutions may provide warnings or block known threats, but users may not always understand why a particular link or message is considered suspicious.

There is a need for a simple system that can analyse manually submitted URLs and SMS messages, provide understandable risk classifications and explain the factors contributing to its predictions.

SafeSurf proposes to address this problem through separate machine learning modules for URL and SMS analysis, supported by an explanation mechanism and safety recommendations.

---

# 4. Motivation

The motivation behind SafeSurf is to improve awareness of phishing links and SMS-based scams through an accessible and understandable detection system.

The project is motivated by:

- Increasing reliance on digital communication and online transactions.
- Difficulty in identifying deceptive links and messages.
- The need for understandable explanations instead of unexplained warnings.
- The importance of promoting safer online behaviour.
- The opportunity to apply machine learning techniques to practical cybersecurity problems.
- The need for a simple platform that allows users to check suspicious content before interacting with it.

---

# 5. Project Objectives

The main objectives of SafeSurf are:

1. To develop a web-based application for analysing manually submitted URLs and SMS messages.
2. To develop a URL detection module using URL-based features and machine learning algorithms.
3. To develop an SMS scam detection module using text preprocessing, TF-IDF and machine learning.
4. To classify submitted inputs into Safe, Suspicious and Scam risk categories using defined and validated classification rules.
5. To provide explanations showing important features or text patterns contributing to predictions.
6. To display appropriate safety recommendations to users.
7. To maintain privacy-conscious scan-history information and dashboard statistics.
8. To evaluate model performance using suitable evaluation metrics such as precision, recall, F1-score and confusion matrices.
9. To integrate the frontend, backend, machine learning modules and database into one application.

---

# 6. Project Scope and Limitations

## 6.1 Project Scope

The proposed project will include:

- A web-based interface for manual URL and SMS submission.
- URL preprocessing and feature extraction.
- URL classification using machine learning algorithms.
- SMS text preprocessing and TF-IDF feature extraction.
- SMS classification using Logistic Regression, with other algorithms considered for comparison.
- Three user-facing risk categories: Safe, Suspicious and Scam.
- An explanation panel showing important contributing features.
- Safety recommendations based on the prediction.
- A dashboard displaying scan statistics and permitted scan history.
- Backend APIs for communication between the frontend and detection modules.
- Privacy-conscious handling of submitted information.

## 6.2 Initial Implementation Scope

To keep the first version achievable, the initial implementation is proposed to:

- Analyse the text and structure of submitted URLs without automatically visiting the websites.
- Focus primarily on English-language SMS messages.
- Use separate URL and SMS detection pipelines.
- Use traditional machine learning algorithms instead of complex deep-learning models.
- Provide manually initiated analysis rather than automatic inbox monitoring.

Support for additional Indian languages, domain-age checking and live webpage inspection may be considered as future improvements.

## 6.3 Project Limitations

- The system will analyse manually submitted URLs and SMS messages; it will not automatically monitor a user's inbox.
- The first version will not automatically open or visit submitted URLs.
- Predictions depend on the quality and coverage of the training datasets.
- New or previously unseen scam patterns may not be detected.
- URL characteristics alone cannot guarantee that a website is safe.
- Synthetic SMS datasets may not fully represent real-world messages.
- English-focused initial SMS detection may not recognise all Indian-language scams.
- False-positive and false-negative predictions are possible.
- The system will provide advisory risk estimates rather than guaranteed security decisions.

---

# 7. Intended Users and Stakeholders

The intended users and stakeholders include:

| User / Stakeholder | Purpose |
|---|---|
| General Internet Users | Check suspicious URLs and SMS messages before interacting with them. |
| Students | Improve awareness of phishing and digital scams. |
| Smartphone Users | Understand potentially deceptive SMS messages. |
| Digital Payment Users | Identify suspicious payment-related messages and links. |
| Project Evaluators and Faculty | Review the technical implementation and project outcomes. |
| Development Team | Develop, test, maintain and improve the application. |

---

# 8. Existing Solutions and Identified Gap

## 8.1 Study of Existing Solutions

Several existing tools provide protection against phishing websites, malicious URLs and suspicious SMS messages.

| Existing Solution | Main Functionality | Identified Limitation / Difference |
|---|---|---|
| Google Safe Browsing | Identifies and warns users about unsafe websites and URLs. | SafeSurf aims to provide explanations based on URL features used by its own machine learning model. |
| VirusTotal | Analyses URLs and files using multiple security engines. | SafeSurf aims to provide a simpler interface with understandable risk explanations. |
| urlscan.io | Analyses websites and provides information about page behaviour and content. | SafeSurf's initial version will analyse URL characteristics without automatically visiting the submitted link. |
| Google Messages | Provides spam detection and protection for SMS messages. | SafeSurf will allow users to manually submit a message and view an explanation of the prediction. |
| Airtel Spam Fighting Network | Provides network-level spam warnings for supported Airtel users. | SafeSurf is proposed as a user-submitted analysis platform rather than a network-level detection system. |

## 8.2 Identified Gap

Based on the preliminary study, the project identifies the following opportunities:

- Provide URL and SMS analysis through one application.
- Display understandable explanations for machine learning predictions.
- Allow users to manually check suspicious content.
- Present risk categories and safety recommendations in a simple interface.
- Provide privacy-conscious scan history and dashboard statistics.
- Explain that predictions are estimates and may contain errors.

SafeSurf does not claim to replace existing cybersecurity tools or provide better detection accuracy. Its proposed contribution is an accessible, explainable analysis experience.

---

# 9. Proposed Solution

SafeSurf proposes a web-based application that uses separate machine learning modules to analyse potentially harmful URLs and deceptive SMS messages.

The user will manually enter a URL or SMS message through the web interface. The frontend will send the submitted information to the backend through an API request.

The backend will identify the selected analysis type and send the input to the appropriate detection module.

## 9.1 URL Detection Module

The URL detection module will analyse characteristics such as:

- URL length.
- Presence of special characters such as `@`.
- IP address used as a hostname.
- Number and structure of subdomains.
- Suspicious keywords.
- Presence of HTTPS.

The initial approach will focus on URL text and extracted features without opening the submitted webpage.

Logistic Regression will be considered as a baseline model, while Random Forest may be evaluated for comparison.

## 9.2 SMS Detection Module

The SMS detection module will analyse the submitted message using text preprocessing and machine learning.

The proposed process includes:

1. Cleaning and preprocessing the message.
2. Converting text into numerical features using TF-IDF.
3. Applying Logistic Regression as the initial classification model.
4. Considering Naive Bayes as an additional comparison model.
5. Identifying important text patterns contributing to the prediction.

## 9.3 Three-Class Risk Classification

The system will display one of three user-facing outcomes:

- **Safe:** Low estimated risk based on the model.
- **Suspicious:** Intermediate or uncertain estimated risk.
- **Scam:** High estimated risk based on the model.

The original datasets do not necessarily contain these same three labels. Therefore, model scores will be mapped into three risk categories using two non-overlapping thresholds selected and evaluated on validation data.

The URL and SMS models may require separate thresholds because their prediction scores and training datasets differ.

The system should avoid presenting an unsupported Safe verdict when an input is invalid, unsupported or cannot be reliably analysed.

## 9.4 Explanation and Safety Recommendations

The application will provide understandable reasons contributing to the prediction.

Examples include:

- Suspicious URL structure.
- Presence of unusual URL characters.
- Suspicious words in a message.
- Language suggesting urgency or requests for confidential information.

These explanations describe the model's decision and do not independently prove that a sender or website is fraudulent.

The system will also display suitable safety recommendations, such as avoiding unknown links and verifying unexpected requests through official channels.

---

# 10. Functional Requirements

Functional requirements describe the operations and services that the application must provide.

| ID | Functional Requirement |
|---|---|
| FR-01 | The system shall provide a user interface for URL and SMS analysis. |
| FR-02 | The system shall allow users to select URL detection or SMS detection. |
| FR-03 | The system shall accept manually submitted URLs. |
| FR-04 | The system shall accept manually submitted SMS messages. |
| FR-05 | The system shall validate inputs before processing them. |
| FR-06 | The system shall extract relevant features from submitted URLs. |
| FR-07 | The system shall preprocess SMS text and generate TF-IDF features. |
| FR-08 | The system shall use trained machine learning models to generate predictions. |
| FR-09 | The system shall display Safe, Suspicious or Scam risk categories according to defined classification rules. |
| FR-10 | The system shall display reasons contributing to the prediction. |
| FR-11 | The system shall provide suitable safety recommendations. |
| FR-12 | The system shall maintain privacy-conscious scan-history information. |
| FR-13 | The system shall display dashboard statistics based on permitted scan records. |
| FR-14 | The system shall display an advisory disclaimer explaining prediction limitations. |

---

# 11. Non-Functional Requirements

Non-functional requirements describe the expected quality, performance and operational characteristics of the application.

| ID | Requirement | Description |
|---|---|---|
| NFR-01 | Usability | The interface should be simple and understandable for users with basic computer knowledge. |
| NFR-02 | Performance | The system should process valid submissions and return results within a reasonable response time. |
| NFR-03 | Security | User inputs should be validated and processed securely. |
| NFR-04 | Privacy | Full SMS messages and complete URLs should not be stored by default. |
| NFR-05 | Reliability | The application should handle invalid inputs and processing errors without crashing. |
| NFR-06 | Maintainability | URL detection, SMS detection, backend and frontend should be organised into separate modules. |
| NFR-07 | Scalability | The modular architecture should allow future improvements to detection models and application features. |
| NFR-08 | Explainability | Predictions should be accompanied by understandable information about contributing features. |
| NFR-09 | Compatibility | The web application should work on commonly used modern web browsers. |
| NFR-10 | Accuracy Evaluation | The models should be evaluated using precision, recall, F1-score and confusion matrices rather than accuracy alone. |

---

# 12. Proposed Technology Stack

The following technologies are proposed for developing SafeSurf. They have been selected based on their suitability for web development, machine learning, data processing and application integration.

| Component | Proposed Technology | Purpose |
|---|---|---|
| Frontend | React.js, HTML, CSS, JavaScript | To develop the user interface and interactive components. |
| Frontend Development Tool | Vite | To create and run the React development environment. |
| Backend | Python, Flask | To handle user requests and communication between modules. |
| Machine Learning | Scikit-learn | To develop, train and evaluate machine learning models. |
| URL Detection | Python, Pandas, NumPy, Scikit-learn | To process URL datasets, extract features and classify URLs. |
| SMS Detection | TF-IDF, Logistic Regression, Scikit-learn | To preprocess SMS messages and classify potentially deceptive messages. |
| Database | SQLite | To maintain permitted scan-history records and dashboard statistics. |
| Data Visualisation | Chart.js | To display dashboard statistics and scan summaries. |
| Development Environment | Visual Studio Code | To write and organise project code. |
| Version Control | Git and GitHub | To manage source code, documentation and team collaboration. |
| API Testing | Postman | To test communication between frontend and backend. |

## 12.1 Technology Selection Rationale

- **React.js:** Supports reusable and interactive user-interface components.
- **Vite:** Provides a convenient development setup for the React frontend.
- **Python:** Provides libraries suitable for data processing and machine learning.
- **Flask:** Provides a lightweight framework for developing backend APIs.
- **Scikit-learn:** Supports traditional machine learning algorithms and model evaluation.
- **SQLite:** Provides a lightweight database suitable for the initial prototype without requiring a separate database server.
- **Chart.js:** Supports the creation of simple dashboard charts.
- **GitHub:** Helps the team collaborate, track changes and maintain project documentation.
- **Postman:** Helps test API requests and responses during backend development.

## 12.2 Alternatives Considered

| Selected Technology | Alternative | Reason for Proposed Selection |
|---|---|---|
| React.js | Plain HTML and JavaScript | React supports reusable components and makes larger interactive interfaces easier to organise. |
| Python | Node.js | Python provides a suitable ecosystem for machine learning and data processing. |
| Flask | Django / FastAPI | Flask is lightweight and suitable for the limited number of APIs proposed for the initial prototype. |
| Scikit-learn | TensorFlow / PyTorch | Traditional machine learning models are sufficient for the initial scope without introducing unnecessary deep-learning complexity. |
| SQLite | MySQL / PostgreSQL | SQLite is suitable for a small prototype and does not require separate database-server setup. |
| Chart.js | D3.js / Recharts | Chart.js can support the simple dashboard visualisations planned for the project. |

The technology stack is proposed at the planning stage and may be refined during implementation.

---

# 13. Preliminary System Architecture

SafeSurf is proposed with three main layers: the frontend layer, backend layer and machine learning layer. A database will support permitted scan-history and dashboard operations.

## 13.1 System Architecture Diagram

```text
                     ┌──────────────────────┐
                     │         USER         │
                     │  Enters URL or SMS   │
                     └──────────┬───────────┘
                                │
                                ▼
              ┌─────────────────────────────────┐
              │          FRONTEND               │
              │                                 │
              │       React.js Website          │
              │                                 │
              │  URL Input / SMS Input          │
              │  Result and Explanation Card    │
              │  Dashboard using Chart.js       │
              └───────────────┬─────────────────┘
                              │
                       JSON API Request
                              │
                              ▼
              ┌─────────────────────────────────┐
              │           BACKEND               │
              │                                 │
              │          Flask API              │
              │                                 │
              │  Input Validation and Routing   │
              └───────────────┬─────────────────┘
                              │
                 ┌────────────┴────────────┐
                 │                         │
                 ▼                         ▼
       ┌──────────────────┐      ┌──────────────────┐
       │ URL DETECTION    │      │ SMS DETECTION    │
       │                  │      │                  │
       │ URL Preprocessing│      │ Text Preprocessing│
       │ Feature Extraction│     │ TF-IDF           │
       │ URL ML Model     │      │ SMS ML Model     │
       └────────┬─────────┘      └────────┬─────────┘
                │                         │
                └────────────┬────────────┘
                             │
                             ▼
              ┌─────────────────────────────────┐
              │       RESULT PROCESSING         │
              │                                 │
              │  Risk Category                  │
              │  Prediction Score               │
              │  Explanation / Reasons          │
              │  Safety Recommendation          │
              └───────────────┬─────────────────┘
                              │
                   ┌──────────┴──────────┐
                   │                     │
                   ▼                     ▼
          ┌────────────────┐   ┌────────────────────┐
          │    SQLITE      │   │ FRONTEND RESPONSE  │
          │                │   │                    │
          │ Permitted Scan │   │ Verdict and Reasons│
          │ History        │   │ Dashboard Updates  │
          │                │   │                    │
          └────────────────┘   └────────────────────┘
```

*The diagram represents the proposed architecture. Actual implementation and integration will be completed during later project phases.*

## 13.2 Architecture Layers

| Layer | Components | Role in the System |
|---|---|---|
| Frontend | React.js, HTML, CSS, JavaScript and Chart.js | Accepts user input, sends requests to the backend, displays predictions and presents dashboard statistics. |
| Backend | Python and Flask | Validates incoming requests, identifies the analysis type, communicates with the appropriate ML module and returns results. |
| URL Detection | URL preprocessing, feature extraction and URL ML model | Analyses URL characteristics and generates a risk prediction. |
| SMS Detection | Text preprocessing, TF-IDF and SMS ML model | Analyses message text and generates a risk prediction. |
| Database | SQLite | Stores permitted scan-history information and statistics. |

## 13.3 Frontend and Backend Communication

React and Flask will operate separately and communicate through APIs.

The frontend will send user input in JSON format. Flask will process the request and return the prediction in JSON format.

The proposed API endpoints are:

| HTTP Method | API Endpoint | Purpose |
|---|---|---|
| POST | `/api/scan/url` | Analyse a submitted URL. |
| POST | `/api/scan/sms` | Analyse a submitted SMS message. |
| GET | `/api/history` | Retrieve permitted scan-history information. |
| GET | `/api/stats` | Retrieve dashboard statistics. |

### Example Request

```json
{
  "input": "http://example.com/verify"
}
```

### Illustrative Response

```json
{
  "verdict": "Suspicious",
  "score": 0.58,
  "reasons": [
    "Suspicious URL characteristics detected"
  ]
}
```

The example values are illustrative only and do not represent actual model output.

The backend will also handle invalid inputs and processing errors by returning suitable error messages.

During development, frontend and backend may run on separate ports. Cross-Origin Resource Sharing (CORS) configuration or a Vite development proxy may be required to allow communication.

## 13.4 Machine Learning Model Integration

Two separate Python detection modules are proposed:

**URL Detection Pipeline**

1. Receive the submitted URL.
2. Validate and preprocess the URL.
3. Extract URL-based features.
4. Pass the features to the trained URL model.
5. Generate the risk score and contributing reasons.

**SMS Detection Pipeline**

1. Receive the submitted SMS message.
2. Preprocess the text.
3. Convert the message into numerical features using the trained TF-IDF vectoriser.
4. Pass the features to the SMS classification model.
5. Generate the risk score and contributing text patterns.

The trained models and associated preprocessing objects are proposed to be saved and loaded when the backend starts. This avoids retraining models for every user submission.

Both modules should return a consistent result structure containing the verdict, score and explanation information so the frontend can display results uniformly.

If an SMS contains a URL, the system may optionally analyse the extracted URL separately. The combined-result policy will be defined during implementation. Submitted URLs will not be automatically opened.

## 13.5 Proposed Application Workflow

1. The user selects URL analysis or SMS analysis.
2. The user manually enters the URL or SMS message.
3. React sends the input to the Flask backend through the appropriate API.
4. Flask validates the input and selects the relevant detection module.
5. The detection module processes the input and generates a prediction.
6. The backend maps the prediction to a risk category and prepares the explanation.
7. The result is returned to the frontend and displayed to the user.
8. Permitted scan information may be stored in SQLite.
9. Dashboard statistics are updated using permitted scan records.

## 13.6 Database and Privacy Considerations

SQLite is proposed for maintaining scan-history information and dashboard statistics.

The initial design will prioritise data minimisation:

- Full SMS messages should not be stored by default.
- Complete URLs and sensitive query parameters should not be stored by default.
- Sensitive values such as OTPs, phone numbers and payment identifiers should not appear in logs.
- Request-body logging containing user-submitted content should be disabled.
- Only necessary scan metadata, such as scan type, verdict and a coarse timestamp, should be considered for storage.

The exact database structure and retention policy will be finalised during implementation.

---

# 14. Module Breakdown

SafeSurf will be divided into separate modules to simplify development, testing and integration.

| Module | Main Responsibilities | Assigned Member |
|---|---|---|
| Project Coordination and Documentation | Requirement analysis, project planning, documentation, progress tracking and integration coordination. | Krisha Kakaniya |
| URL Detection Module | URL dataset preparation, URL preprocessing, feature extraction, model development and evaluation. | Nupur Padaria |
| SMS Detection Module | SMS dataset preparation, text preprocessing, TF-IDF feature extraction, model development and evaluation. | Kikani Manav Kishorbhai |
| System Architecture and Backend Integration | Preliminary architecture, backend API development, frontend-backend communication and database integration. | Kotak Bansi Rajiv |
| Frontend and Dashboard | User interface, input forms, prediction display and dashboard presentation. | Krisha Kakaniya |
| Explanation and Safety Recommendation | Displaying important prediction factors and suitable safety guidance. | Krisha Kakaniya, with support from both detection module members |
| Testing and Evaluation | Functional testing, model evaluation, integration testing and error identification. | All four members |

## 14.1 Module Integration

The URL and SMS detection modules will operate separately but connect to the application through the backend.

The backend will receive user input, identify the selected analysis type, communicate with the appropriate detection module and return the prediction and explanation to the frontend.

All team members will participate in integration testing and review so that the complete system works as one application.

---

# 15. Team Member Responsibilities

The project work will be distributed among four members according to their assigned responsibilities.

| Team Member | Role | Detailed Responsibilities |
|---|---|---|
| Krisha Kakaniya | Project Coordinator and Documentation Lead | Coordinate team activities, maintain project documentation, track progress, communicate faculty feedback, coordinate integration and contribute to frontend and explanation features. |
| Nupur Padaria | URL Detection Module Lead | Research and select suitable URL datasets, prepare URL features, study detection algorithms, develop the URL model and evaluate its performance. |
| Kikani Manav Kishorbhai | SMS Detection Module Lead | Research SMS datasets, prepare message preprocessing steps, implement TF-IDF and Logistic Regression, investigate class imbalance and evaluate SMS detection performance. |
| Kotak Bansi Rajiv | System Architecture and Backend Integration Lead | Prepare system architecture, design backend APIs, coordinate frontend-backend communication, integrate detection modules and manage database-related implementation. |

## 15.1 Team Collaboration

Although each member has an assigned module, all members are expected to:

- Understand the overall project workflow.
- Share progress and technical difficulties regularly.
- Review one another's work.
- Participate in testing and integration.
- Contribute to the final demonstration and project presentation.

---

# 16. Project Milestone Plan

The following is a proposed milestone plan for completing the project in stages. The schedule may be adjusted according to faculty instructions and project progress.

| Phase | Planned Activities | Expected Deliverable |
|---|---|---|
| Week 1 | Requirement analysis, dataset research, existing-system study, team responsibilities and preliminary project planning. | Project Baseline Report and research documents. |
| Week 2 | Finalise datasets, inspect data, perform data cleaning and define feature extraction methods. | Prepared datasets and preprocessing plan. |
| Week 3 | Implement URL and SMS preprocessing and develop initial machine learning models. | Initial detection models. |
| Week 4 | Evaluate models, handle class imbalance and refine classification methods. | Model evaluation results. |
| Week 5 | Develop frontend, backend APIs and connect the detection modules. | Integrated application prototype. |
| Week 6 | Implement explanations, safety recommendations, dashboard and privacy-conscious scan history. | Functional application with dashboard. |
| Week 7 | Perform integration testing, error handling, performance checks and improvements. | Tested application and evaluation report. |
| Week 8 | Final documentation, presentation preparation and project demonstration. | Final project submission and demonstration. |

**Note:** This is an indicative planning schedule, not a claim that these milestones have already been completed.

---

# 17. Risks and Mitigation

The development of SafeSurf may involve technical, data-related and operational challenges.

| No. | Identified Risk | Possible Impact | Proposed Mitigation |
|---|---|---|---|
| 1 | Poor-quality or unsuitable datasets | Unreliable model predictions. | Inspect datasets, verify labels and document dataset limitations. |
| 2 | Class imbalance | The model may overlook less frequent scam messages. | Compare class-weighted models and evaluate precision, recall and F1-score. |
| 3 | Unseen scam patterns | New phishing techniques may not be recognised. | Evaluate using separate test data and document model limitations. |
| 4 | False-positive predictions | Genuine messages or URLs may be marked suspicious. | Tune classification thresholds and evaluate false alarms. |
| 5 | False-negative predictions | Harmful content may receive a low-risk prediction. | Evaluate recall and clearly communicate that predictions are advisory. |
| 6 | Difficulty integrating modules | Frontend, backend and models may not communicate correctly. | Define API formats early and perform integration testing. |
| 7 | Privacy risks | Submitted messages or URLs may contain personal information. | Minimise data collection, avoid storing raw inputs by default and disable sensitive request logging. |
| 8 | URL dataset bias | The model may learn dataset-specific patterns and wrongly flag legitimate URLs with longer paths. | Inspect URL distributions, identify possible dataset bias and test on additional legitimate URL examples. |
| 9 | Incorrect API communication | Frontend and backend may exchange incompatible data. | Define consistent JSON request and response formats and test APIs during development. |
| 10 | Unsafe URL inspection | Automatically visiting a malicious URL could expose the system to security risks. | Analyse URL text and extracted features without automatically opening submitted URLs. |
| 11 | Limited development time | Some planned features may remain incomplete. | Prioritise core URL and SMS detection before optional improvements. |
| 12 | Language limitations | English-focused SMS detection may not recognise messages in other languages. | Clearly document initial language limitations and consider additional language testing in future work. |

## 17.1 General Limitations

SafeSurf will be an academic prototype. Its predictions will depend on training data, selected features and model performance. It will not guarantee that every harmful URL or scam message can be detected.

---

# 18. Faculty Suggestions and Action Plan

The project was approved with suggestions. The following action plan explains how the team intends to address each suggestion during development.

| No. | Faculty Suggestion | Proposed Action |
|---|---|---|
| 1 | Name datasets for both modules, including public phishing URL and SMS datasets, preferably with India-specific scam messages. | Use the PhiUSIIL dataset for URL research and the UCI SMS Spam Collection and Mishra and Soni SMS dataset for SMS research. Investigate an Indian synthetic scam SMS collection for additional language and context testing. Verify dataset versions, labels, licences and suitability before final selection. |
| 2 | Explain how class imbalance will be handled. | Inspect class distributions, compare ordinary and class-weighted models, and evaluate using precision, recall, F1-score and confusion matrices. Apply any oversampling only to training data. |
| 3 | Explain how the three classes Safe, Suspicious and Scam will be produced. | Convert model risk scores into three user-facing risk categories using two non-overlapping thresholds selected on validation data. Evaluate the thresholds for missed scams and false alarms. |
| 4 | Explain how the project differs from existing tools. | Provide manual URL and SMS analysis in one platform, understandable prediction explanations and safety recommendations. Document the differences without claiming superior detection accuracy. |
| 5 | Add privacy measures and a disclaimer explaining that results are advisory because false positives and false negatives are possible. | Avoid storing full SMS messages and complete URLs by default, minimise scan-history information, disable sensitive request-body logging and display a clear advisory disclaimer with results. |

## 18.1 Planned Disclaimer

SafeSurf will display the following advisory message:

> SafeSurf estimates risk based on the submitted URL or message and the patterns learned by its machine learning models. It cannot guarantee that a URL or message is safe or harmful. False-positive and false-negative predictions are possible. Verify unexpected requests through the organisation's official application or trusted contact number.

## 18.2 Status of Faculty Suggestions

The suggestions have been considered in the project planning and research stage. Their actual implementation and validation will be documented during subsequent development and testing.

---

# 19. References

The following sources were consulted or identified during the preliminary research and planning of SafeSurf.

## 19.1 Datasets

1. UCI Machine Learning Repository, SMS Spam Collection:  
   https://archive.ics.uci.edu/dataset/228/sms+spam+collection

2. Mishra and Soni, SMS dataset, Mendeley Data:  
   https://data.mendeley.com/datasets/f45bkkt8pr/1

3. Indian Scam SMS Synthetic Audited Dataset:  
   https://huggingface.co/datasets/Ridham115/indian-scam-sms-synthetic-audited

4. PhiUSIIL Phishing URL Dataset, UCI Machine Learning Repository:  
   https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset

5. ISCX-URL2016 Dataset, University of New Brunswick:  
   https://www.unb.ca/cic/datasets/url-2016.html

6. PhishTank:  
   https://phishtank.org/

## 19.2 Machine Learning and Technical Documentation

7. Scikit-learn, TF-IDF Vectorizer:  
   https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html

8. Scikit-learn, Logistic Regression:  
   https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html

9. Scikit-learn Documentation:  
   https://scikit-learn.org/

10. Flask Documentation:  
    https://flask.palletsprojects.com/

11. React Documentation:  
    https://react.dev/

12. Vite Documentation:  
    https://vite.dev/

13. SQLite Documentation:  
    https://www.sqlite.org/docs.html

14. Chart.js Documentation:  
    https://www.chartjs.org/docs/latest/

15. Flask-CORS Documentation:  
    https://flask-cors.readthedocs.io/

## 19.3 Existing Cybersecurity Solutions and Official Resources

16. Google Safe Browsing:  
    https://safebrowsing.google.com/

17. Google Messages Spam Protection:  
    https://support.google.com/messages/answer/9327903

18. VirusTotal:  
    https://www.virustotal.com/

19. urlscan.io:  
    https://urlscan.io/

20. Airtel Spam Fighting Network:  
    https://airtelcms.airtel.in/spam-fighting-network/

21. Department of Telecommunications, Sanchar Saathi:  
    https://sancharsaathi.gov.in/

## 19.4 Dataset and Research Usage Note

Dataset descriptions, published counts, labels and licence conditions should be checked against their original sources before final model development. Any dataset modifications, exclusions and preprocessing steps will be documented in later project reports.

The references listed above support the preliminary research and proposed technical approach. They do not represent completed model experiments or verified performance results.

---

**Final Note:** This report describes the proposed project at the Week 1 planning stage. Model training, implementation, integration and performance results will be documented only after they are actually completed.
