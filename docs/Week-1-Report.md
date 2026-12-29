# WEEK 1 – PROJECT BASELINE REPORT

## SafeSurf: An Explainable Machine Learning System for Malicious URL and SMS Scam Detection

**Project ID:** PRJ_IT_4_2027_2

**Major Domain:** Cybersecurity / Blockchain

**Project Category:** Software

**Academic Year:** 2026–2027

### Team Details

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

SafeSurf aims to provide a simple platform where users can manually enter a URL or SMS message and receive an estimated risk classification.

The system will use machine learning techniques to analyse URL characteristics and SMS text. It will display one of three proposed outcomes: Safe, Suspicious or Scam, along with an explanation of the factors contributing to the prediction and suitable safety recommendations.

The project aims to make basic cyber-threat awareness more accessible through an understandable and user-friendly interface.

# 3. Background and Problem Statement

## 3.1 Background

Phishing websites and SMS-based scams are common cybersecurity concerns. Attackers may create misleading URLs that resemble trusted websites or send deceptive messages that create urgency and encourage users to share confidential information.

Traditional users may find it difficult to identify such threats because suspicious messages and links can appear similar to genuine communication.

Machine learning techniques can help analyse patterns in URLs and message content to estimate potential risks.

## 3.2 Problem Statement

Users often face difficulty distinguishing genuine URLs and SMS messages from potentially harmful ones. Existing security solutions may provide warnings or block known threats, but users may not always understand why a particular link or message is considered suspicious.

There is a need for a simple system that can analyse manually submitted URLs and SMS messages, provide understandable risk classifications and explain the factors contributing to its predictions.

SafeSurf proposes to address this problem through separate machine learning modules for URL and SMS analysis, supported by an explanation mechanism and safety recommendations.

# 4. Motivation

The motivation behind SafeSurf is to improve awareness of phishing links and SMS-based scams through an accessible and understandable detection system.

The project is motivated by:

- Increasing reliance on digital communication and online transactions.
- Difficulty in identifying deceptive links and messages.
- The need for understandable explanations instead of unexplained warnings.
- The importance of promoting safer online behaviour.
- The opportunity to apply machine learning techniques to practical cybersecurity problems.

# 5. Project Objectives

The main objectives of SafeSurf are:

1. To develop a web-based application for analysing manually submitted URLs and SMS messages.
2. To develop a URL detection module using URL-based features and machine learning algorithms.
3. To develop an SMS scam detection module using text preprocessing, TF-IDF and machine learning.
4. To classify submitted inputs into Safe, Suspicious and Scam risk categories using defined and validated classification rules.
5. To provide explanations showing important features or text patterns contributing to predictions.
6. To display appropriate safety recommendations to users.
7. To maintain privacy-conscious scan history and dashboard statistics.
8. To evaluate model performance using suitable evaluation metrics such as precision, recall, F1-score and confusion matrices.

# 6. Project Scope and Limitations

## 6.1 Project Scope

The proposed project will include:

- A web-based interface for manual URL and SMS submission.
- URL preprocessing and feature extraction.
- URL classification using machine learning algorithms.
- SMS text preprocessing and TF-IDF feature extraction.
- SMS classification using Logistic Regression.
- Three user-facing risk categories: Safe, Suspicious and Scam.
- An explanation panel showing important contributing features.
- Safety recommendations based on the prediction.
- A dashboard displaying scan statistics and permitted scan history.
- Privacy-conscious handling of submitted information.

## 6.2 Project Limitations

- The system will analyse manually submitted URLs and SMS messages; it will not automatically monitor a user's inbox.
- The first version will not automatically open or visit submitted URLs.
- Predictions depend on the quality and coverage of the training datasets.
- New or previously unseen scam patterns may not be detected.
- URL characteristics alone cannot guarantee that a website is safe.
- Synthetic SMS datasets may not fully represent real-world messages.
- False-positive and false-negative predictions are possible.
- The system will provide advisory risk estimates rather than guaranteed security decisions.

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

# 8. Existing Solutions and Identified Gap

## 8.1 Study of Existing Solutions

Several existing tools provide protection against phishing websites, malicious URLs and suspicious SMS messages.

| Existing Solution | Main Functionality | Identified Limitation / Difference |
|---|---|---|
| Google Safe Browsing | Identifies and warns users about unsafe websites and URLs. | SafeSurf aims to provide explanations based on URL features used by its own ML model. |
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

SafeSurf does not claim to replace existing cybersecurity tools or provide better detection accuracy. Its proposed contribution is an accessible, explainable analysis experience.

# 9. Proposed Solution

SafeSurf proposes a web-based application that uses separate machine learning modules to analyse potentially harmful URLs and deceptive SMS messages.

The user will manually enter a URL or SMS message. The backend will identify the input type and send it to the appropriate detection module.

The URL detection module will extract characteristics such as URL length, special characters, hostname structure and suspicious keywords.

The SMS detection module will preprocess the submitted text and convert it into numerical features using TF-IDF before classification using Logistic Regression.

The system will convert model outputs into three user-facing risk categories:

- **Safe:** Low estimated risk based on the model.
- **Suspicious:** Uncertain or intermediate estimated risk.
- **Scam:** High estimated risk based on the model.

The classification thresholds and mapping of original dataset labels will be determined and evaluated using validation data.

The application will also display important contributing features or text patterns, safety recommendations and permitted scan-history statistics.

The proposed solution aims to make cybersecurity warnings easier to understand while clearly communicating the limitations of machine learning predictions.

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

**Note:** These requirements describe the proposed system. Their implementation and testing status will be reported in later project stages.

**Note:** This report describes the proposed project at the Week 1 planning stage. Model training, implementation and performance results will be documented only after they are actually completed.
