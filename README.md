# CampusConnect

CampusConnect is a modern social platform designed specifically for university communities. It provides a space for students, faculty, and staff to connect, share ideas through blogs, and stay updated with campus life.

## Features

-   **User Authentication:** Secure registration and login using JWT-based authentication.
-   **User Profiles:** Customizable user profiles with personal information and activity history.
-   **Blog Management:** Create, read, update, and delete blog posts with ease.
-   **Responsive UI:** A clean and modern user interface that works across various devices.
-   **Real-time Interaction:** Engaging features for community building.
-   **Media Support:** Ability to upload and manage images (e.g., profile pictures).

## Technology Stack

-   **Backend:** [FastAPI](https://fastapi.tiangolo.com/) (Python)
-   **Database:** [MongoDB](https://www.mongodb.com/)
-   **Templating Engine:** [Jinja2](https://jinja.palletsprojects.com/)
-   **Authentication:** JWT (JSON Web Tokens) with `python-jose` and `passlib`.
-   **Validation:** [Pydantic](https://docs.pydantic.dev/)
-   **Image Processing:** [Pillow](https://python-pillow.org/)
-   **Server:** [Uvicorn](https://www.uvicorn.org/)

## Project Structure

```text
CampusConnect/
├── app/                # Application logic, routers, templates, and static files
│   ├── routers/        # API route definitions
│   ├── static/         # CSS, JS, and user uploads
│   └── templates/      # Jinja2 HTML templates
├── database/           # MongoDB connection, models, schemas, and CRUD operations
├── documentation/      # Detailed architecture and quickstart guides
├── main.py             # Application entry point
├── requirements.txt    # Python dependencies
└── .env                # Environment variables (to be created)
```

## Installation & Setup

### Prerequisites

-   Python 3.11+
-   MongoDB (Running locally or a cloud instance like MongoDB Atlas)

### Steps

1.  **Clone the Repository:**
    ```bash
    git clone <repository-url>
    cd CampusConnect
    ```

2.  **Create a Virtual Environment:**
    ```bash
    python -m venv venv
    # Activate on Windows:
    .\venv\Scripts\activate
    # Activate on macOS/Linux:
    source venv/bin/activate
    ```

3.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure Environment Variables:**
    Create a `.env` file in the root directory and add the following:
    ```env
    MONGODB_URI=mongodb://localhost:27017
    DATABASE_NAME=campusconnect
    SECRET_KEY=your_super_secret_key_here
    ALGORITHM=HS256
    ACCESS_TOKEN_EXPIRE_MINUTES=10080
    ```

## Running the Application

Start the development server with auto-reload:

```bash
uvicorn main:app --reload
```

The application will be accessible at `http://localhost:8000`.

### API Documentation

Once the server is running, you can access the interactive API documentation:
-   **Swagger UI:** [http://localhost:8000/docs](http://localhost:8000/docs)
-   **ReDoc:** [http://localhost:8000/redoc](http://localhost:8000/redoc)

## Documentation

For more detailed information, please refer to the files in the `documentation/` directory:
-   [Architecture Overview](documentation/ARCHITECTURE.md)
-   [Detailed Quickstart](documentation/QUICKSTART.md)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request or open an issue for any bugs or feature requests.


