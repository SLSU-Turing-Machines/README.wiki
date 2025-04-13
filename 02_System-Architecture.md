
## System Architecture  
**Target Platforms:** Android (Flutter), Web (ReactJS)

This system follows a **client-server architecture** where mobile and web clients communicate with a centralized API to access phishing detection and reporting services. It is designed for scalability, modularity, and platform independence, powered by AI models hosted on the cloud.

---

### Level Architecture

```text
+------------------------+            +--------------------------+            +-----------------------+
|                        |            |                          |            |                       |
|    Android Client      +----------->+                          +<-----------+     Web Client        |
|    (Flutter Mobile App)|            |      RESTful API         |            |     (ReactJS Web App) |
|                        |            |     (API Gateway Layer)  |            |                       |
+------------------------+            +------------+-------------+            +-----------------------+
                                                  |
                                                  |
                                                  v
                                  +-------------------------------+
                                  |      AI Detection Engine      |
                                  |  (ML Model + Prediction API)  |
                                  |  - Phishing URL Classifier    |
                                  |  - Confidence Score Output    |
                                  |  - Hosted on Cloud            |
                                  +-------------------------------+
                                                  |
                                                  |
                                                  v
                                  +-------------------------------+
                                  |         Database Layer         |
                                  | - Phishing URLs & Metadata     |
                                  | - User Reports & Feedback      |
                                  | - Global and Personal History  |
                                  +-------------------------------+
```

---

### Components Overview

#### Client Side (Android & Web)

- **Android App (Flutter)**  
  A cross-platform mobile app built with Flutter and deployed on Android. It allows users to:
  - Input URLs for phishing analysis
  - Receive real-time detection results
  - Submit phishing reports
  - View personal and global report history

- **Web App (ReactJS)**  
  A fully responsive interface for desktop users with the same capabilities as the mobile app.

**Shared UI Features:**
- URL input field
- Detection result with confidence meter
- Reporting interface
- History of reports
- Dark/light mode toggle

---

#### API Layer

- Acts as a secure intermediary between clients and backend services
- Uses **RESTful API standards**
- Handles:
  - Authentication
  - Phishing analysis requests
  - Report submissions
  - Data retrieval

---

#### AI Detection Engine

- Powered by a **machine learning model** trained on phishing vs. legitimate URLs
- Extracts and analyzes features such as:
  - URL structure
  - Domain reputation
  - SSL/HTTPS presence
- Returns a **classification** (Phishing or Legitimate) and a **confidence score**
- Hosted on cloud-based infrastructure (e.g., AWS Lambda, Google Cloud Run, or Heroku)

---

#### Database Layer

- Stores:
  - Analyzed URLs
  - User-submitted reports
  - Detection results
  - User feedback and histories
- Can be implemented using:
  - **Firebase Firestore** for real-time syncing

---


### Key Design Considerations

- **Security:** All communications are encrypted using HTTPS. User data and reports are authenticated and sanitized.
- **Scalability:** Backend services can scale independently (e.g., AI engine hosted serverlessly).
- **Maintainability:** Modular components allow easy updating of the AI model, UI, or backend logic.
- **User Accessibility:** UI is designed to be intuitive, with dark mode, responsive layout, and platform-native interactions.


