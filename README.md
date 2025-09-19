# NFC Data Management System 💳

This project comprises a suite of applications designed for secure data management using DESFire NFC technology. It includes a **Golang PC application** for low-level NFC reading, a **cross-platform mobile app** (React Native/Kotlin) for on-the-go access, and a **Django-based web system** for centralized data tracking and verification. The entire solution streamlines the process of reading, writing, and managing encrypted data on NFC chips, primarily for institutional and student data.

-----

## Features ✨

  * **Secure NFC Data Handling:** Reads and manages encrypted data from DESFire NFC chips.
  * **Cross-Platform Support:** Solutions for both desktop (Windows) and mobile (Android/iOS) platforms.
  * **Full-Stack Integration:** Cohesive data management system from the physical NFC chip to a centralized web database.
  * **Modular Design:** Separate components for different tasks (reading, mobile access, web-based tracking).

-----

## Installation ⚙️

Setting up the entire system involves configuring three separate components: the PC application, the mobile application, and the web-based data management system.

### 1\. PC Application (Golang)

This application is responsible for initial data reading from the NFC chip.

  * **Prerequisites:** Ensure you have the Go programming language installed.
  * **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/nfc-pc-app.git
    cd nfc-pc-app
    ```
  * **Install Dependencies:**
    ```bash
    go mod tidy
    ```
  * **Build and Run:**
    ```bash
    go build -o nfc-reader.exe
    ./nfc-reader.exe
    ```
    *Note: The application requires specific registry access on Windows, which might need administrative privileges.*

### 2\. Mobile Application (React Native/Kotlin)

This component extends the NFC reading capability to mobile devices.

  * **Prerequisites:** You need Node.js, npm/yarn, and an Android/iOS development environment (Android Studio/Xcode).
  * **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/nfc-mobile-app.git
    cd nfc-mobile-app
    ```
  * **Install Dependencies:**
    ```bash
    npm install
    ```
  * **Run on Device/Emulator:**
    ```bash
    npx react-native run-android
    # or
    npx react-native run-ios
    ```

### 3\. Smart Data Management System (Django)

This is the backend for tracking and verifying the NFC data.

  * **Prerequisites:** Python and pip.
  * **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/smart-data-management-system.git
    cd smart-data-management-system
    ```
  * **Create Virtual Environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```
  * **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
  * **Database Setup:**
    Configure your PostgreSQL database settings in `settings.py`.
    ```bash
    python manage.py makemigrations
    python manage.py migrate
    python manage.py createsuperuser
    ```
  * **Run the Server:**
    ```bash
    python manage.py runserver
    ```
    *Note: This will run the web server on your local machine, typically at `http://127.0.0.1:8000`.*

-----


## License 📜

This project is licensed under the MIT License. See the `LICENSE` file for more details.
