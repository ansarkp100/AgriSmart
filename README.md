# AgriSmart – Smart Agriculture System

AgriSmart is a smart agriculture project developed using Python and Django, with machine learning components to support agricultural data analysis and intelligent farming solutions.

## Project Overview

The project combines web application development, agricultural datasets, and machine learning modules to provide a platform for smart agriculture.

## Features

- Django-based web application
- Agricultural data management
- Dataset handling and processing
- Machine learning model integration
- ML training modules
- Separate farming application module
- Structured model management

## Technologies Used

- Python
- Django
- Machine Learning
- Pandas
- NumPy
- Scikit-learn
- SQLite
- HTML
- CSS
- JavaScript

## Project Structure

```text
AgriSmart/
│
├── agrismart/       # Main Django project
│
├── dataset/         # Agricultural datasets
│
├── farming/         # Farming application
│
├── ml_models/       # Machine learning models
│
├── ml_training/     # Model training modules
│
├── create_datasets.py
│
├── manage.py        # Django management script
│
├── requirements.txt
│
├── .gitignore
│
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/ansarkp100/AgriSmart.git
```

### 2. Navigate to the project directory

```bash
cd AgriSmart
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Apply database migrations

```bash
python manage.py migrate
```

### 7. Run the development server

```bash
python manage.py runserver
```

Open your browser:

```text
http://127.0.0.1:8000/
```

## Machine Learning Components

The project includes dedicated directories for:

- Machine learning model storage (`ml_models/`)
- Model training (`ml_training/`)
- Dataset management (`dataset/`)

Refer to the source code for the specific algorithms and training workflows implemented.

## Future Enhancements

- Improve machine learning prediction capabilities.
- Add more agricultural datasets.
- Enhance the user interface.
- Integrate real-time agricultural data.
- Deploy the application online.

## Author

**K ANSAR**

- GitHub: https://github.com/ansarkp100
- LinkedIn: https://www.linkedin.com/in/k-ansar/
- Personal Portfolio: https://ansarkp10.github.io/
- Projects Portfolio: https://akprojecthub.github.io/

---

Developed by K ANSAR

If you find this project useful, consider giving it a star!
