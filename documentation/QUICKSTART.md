# Quickstart Guide

This guide will help you get the CampusConnect application up and running on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed:

*   **Python 3.11.9**
*   **pip** (Python package installer)

## Installation

1.  **Clone the repository:**

    ```bash
    git clone <repository-url>
    cd CampusConnect
    ```

2.  **Create a virtual environment:**

    It is recommended to use a virtual environment to manage project dependencies.

    ```bash
    python -m venv venv
    ```

3.  **Activate the virtual environment:**

    *   **On Windows:**
        ```bash
        .\venv\Scripts\activate
        ```
    *   **On macOS and Linux:**
        ```bash
        source venv/bin/activate
        ```

4.  **Install dependencies:**

    Install all the required packages from `requirements.txt`.

    ```bash
    pip install -r requirements.txt
    ```

## Running the Application

You can run the application in two ways:

**1. Using Uvicorn:**

   This is the recommended way to run the application for development, as it provides auto-reloading.

   ```bash
   uvicorn main:app --reload
   ```

**2. Using Python:**

   You can also run the `main.py` script directly.

   ```bash
   python main.py
   ```

The application will be available at [http://127.0.0.1:8000](http://127.0.0.1:8000).
