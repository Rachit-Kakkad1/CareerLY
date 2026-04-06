# 🚀 Intelligent Career Guidance System (Career.ly)

<p align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png" width="100%">
</p>

<div align="center">

  ![GitHub last commit](https://img.shields.io/github/last-commit/username/repository?style=for-the-badge&color=00d2ff)
  ![GitHub stars](https://img.shields.io/github/stars/username/repository?style=for-the-badge&color=3a7bd5)
  ![GitHub forks](https://img.shields.io/github/forks/username/repository?style=for-the-badge&color=00d2ff)
  ![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)
  ![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
  ![PHP](https://img.shields.io/badge/PHP-7.4+-777BB4?style=for-the-badge&logo=php&logoColor=white)

  <h3 align="center">"Empowering Engineering Dreams through Data-Driven Insights"</h3>

  <p align="center">
    An AI-powered ecosystem that predicts, guides, and accelerates your professional journey.
    <br />
    <a href="#-key-features"><strong>Explore Features »</strong></a>
    <br />
    <br />
    <a href="#-installation--setup">Setup Guide</a>
    ·
    <a href="https://github.com/username/repository/issues">Report Bug</a>
    ·
    <a href="https://github.com/username/repository/issues">Request Feature</a>
  </p>
</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png" width="100%">
</p>

---

## 🌟 Why Career.ly?
Transitioning from engineering to the professional world is daunting. **Career.ly** leverages the power of **Machine Learning** to bridge the gap between academic skills and industry expectations. We don't just predict; we provide the roadmap.

> "The best way to predict the future is to create it." — *Career.ly*

---

## 🔥 Key Features

| Feature | Description |
| :--- | :--- |
| **🧠 ML Career Oracle** | Predicts one of **17 unique job roles** using a high-precision Bagging Classifier. |
| **📚 Knowledge Hub** | A curated network of study materials, blogs, and industry insights tailored to results. |
| **🎓 Skill Bridge** | Integrated links to top-tier online courses to help you master your predicted role. |
| **🔐 Personalized Dashboard** | Secure user authentication (PHP/MySQL) to save results and track progress. |
| **📱 Cross-Platform** | Fully responsive Bootstrap-based UI for mobile, tablet, and desktop usage. |

---

## 🛠️ Tech Stack & Architecture

### **Built With**
*   **Backend (Core Logic):** [PHP](https://www.php.net/) for robust User Management & Authentication.
*   **Machine Learning Engine:** [Python Flask](https://flask.palletsprojects.com/) serving a trained `.pkl` model.
*   **Database:** [MySQL](https://www.mysql.com/) for persistent data storage.
*   **Frontend:** [Bootstrap 4.5](https://getbootstrap.com/), HTML5, CSS3, JavaScript.
*   **ML Libraries:** Scikit-Learn, NumPy, Pickle.

### **System Workflow (Architecture)**
```mermaid
graph TD
    A[User Hits PHP Interface] --> B{Logged In?}
    B -- No --> C[Auth / Register]
    B -- Yes --> D[Dashboard / Career Test]
    D --> E[Submit Skills & Interests]
    E -->|JSON Post| F[Flask ML API]
    F --> G[Load Pickled Bagging Model]
    G --> H[Predict Top Job Role]
    H -->|Response| I[Display Recommended Career]
    I --> J[Show Courses & Resources]
    C --> B
```

---

## 📊 Data Science Deep Dive
The heart of **Career.ly** is a model trained on curated data from over **9,100 professionals**.

### **Prediction Categories (17 Roles):**
*   `AI / ML Specialist` · `Data Scientist` · `Cyber Security Specialist`
*   `Software Developer` · `Database Administrator` · `Graphics Designer`
*   `Project Manager` · `Network Engineer` · `API Specialist` ... and more.

### **Attribute Analysis:**
The prediction is based on **20+ multi-dimensional attributes**, including:
*   `Database Fundamentals` · `Computer Architecture` · `Programming Skills`
*   `Soft Skills` · `Project Management` · `Troubleshooting` · `Forensics`

---

## 🛠️ Installation & Setup

### **Phase 1: Web Server (XAMPP)**
1.  **Clone the Repo**:
    ```bash
    git clone https://github.com/username/repository.git
    ```
2.  **Move Files**: Place the project folder inside your XAMPP `htdocs` directory.
3.  **Database Configuration**:
    *   Open `localhost/phpmyadmin`.
    *   Create a database named `my_db`.
    *   **Import Schema**: (Create the `users` table with standard `id`, `username`, `password` fields).
4.  **Launch**: Access through `http://localhost/Career%20Assistance/main.php`.

### **Phase 2: ML API (Flask)**
1.  **Environment Setup**:
    ```bash
    pip install flask flask-cors numpy scikit-learn
    ```
2.  **Start the Engine**:
    ```bash
    python testapp.py
    ```
    *The ML service will spark life at `http://127.0.0.1:5000/`.*

---

## 📂 Project Structure
```bash
.
├── 📂 css                     # Modern styling scripts
├── 📂 js                      # Interactive components
├── 📂 img                     # High-quality assets
├── 📄 main.php                # Dashboard & Landing Page
├── 📄 config.php              # Database Connect Logic
├── 📄 testapp.py              # Flask ML API Entry Point
├── 📄 careerlast.pkl          # Pre-trained ML weights (Brain)
├── 📄 dataset9000.csv         # Raw training data
└── 📄 README.md               # You are here!
```

---

## 🛤️ Roadmap
- [ ] **Phase 1**: Initial release with 17 core IT roles.
- [ ] **Phase 2**: Integration with real-time job portals (LinkedIn API).
- [ ] **Phase 3**: AI-powered resume builder based on predictions.
- [ ] **Phase 4**: Mentorship connection portal.

---

## 🤝 Contributing
Contributions are what make the open-source community an amazing place to learn and create!
1.  Fork the Project.
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4.  Push to the Branch (`git push origin feature/AmazingFeature`).
5.  Open a Pull Request.

## ⚖️ License
Distributed under the **MIT License**. See `LICENSE` for more information.

---
<div align="center">
  <sub>Built with ❤️ by Team Career.ly</sub>
</div>










