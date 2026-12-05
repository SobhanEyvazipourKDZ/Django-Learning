# Django Learning

Learning Django step by step with commits documenting my progress from Maktabkhooneh Django learning
course instructed by Ali Bigdeli.

## Project Overview

This project serves as an introduction to web development with Django, covering the fundamental concepts required to build and run a Django web application.

It includes project setup, virtual environment configuration, dependency management, database modeling, and separate development and production settings.

## Topics Covered

- Introduction to Django and its core concepts.
- Django project setup and configuration.
- Python virtual environments and dependency management.
- Django application structure and organization.
- Database models and schema design.
- Development and production environment configurations.
- Running and managing Django applications.

## Technologies Used

- **Python**
- **Django**
- **MySQL**
- **HTML**
- **CSS**
- **Git**
- **Virtual Environments**

## Project Structure

The project follows Django's standard project organization, with separate configuration modules for different environments.

    django-learning/
    │
    ├── manage.py
    ├── requirements.txt
    │
    └── mysite/
        ├── setting/
        │   ├── dev.py
        │   └── prod.py
        └── ...

## Getting Started

### Prerequisites

Make sure Python and pip are installed on your system.

### Installation

Clone the repository:

    git clone https://github.com/SobhanEyvazipourKDZ/django-learning.git

Navigate to the project directory:

    cd mysite

### Create a Virtual Environment

Create a virtual environment:

    python -m venv venv

Activate the virtual environment:

**Windows:**

    venv\Scripts\activate

**Linux / macOS:**

    source venv/bin/activate

### Install Dependencies

Install the required packages:

    pip install -r requirements.txt

## Running the Project

### Development Environment

Run the application using the default settings:

    python manage.py runserver

Alternatively, explicitly specify the development settings:

    python manage.py runserver 0.0.0.0:8000 --settings=mysite.setting.dev

### Production Environment

Run the application with production settings:

    python manage.py runserver 0.0.0.0:8000 --settings=mysite.setting.prod

**Note:** The production configuration requires the appropriate environment variables and database setup. MySQL should be configured either locally or through the project's Docker environment.

## Author

**Sobhan Eyvazipour**

- GitHub: [@SobhanEyvazipourKDZ](https://github.com/SobhanEyvazipourKDZ)
