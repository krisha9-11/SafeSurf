# SafeSurf – Week 1 Report

This folder contains project documentation.

## Project ID
PRJ_IT_4_2027_2

## Project Title
SafeSurf: An Explainable Machine Learning System for Malicious URL and SMS Scam Detection.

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

---

**Note:** This report describes the proposed project at the Week 1 planning stage. Model training, implementation and performance results will be documented only after they are actually completed.
