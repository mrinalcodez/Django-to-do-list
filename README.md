# Django Learning Project

This is a basic Django project to help you learn the framework.

## Setup Instructions

1. Create a virtual environment:
   ```
   python -m venv venv
   ```

2. Activate the virtual environment:
   - Windows:
     ```
     .\venv\Scripts\activate
     ```
   - Unix/MacOS:
     ```
     source venv/bin/activate
     ```

3. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

4. Run migrations:
   ```
   python manage.py migrate
   ```

5. Start the development server:
   ```
   python manage.py runserver
   ```

The server will start at http://127.0.0.1:8000/

## Project Structure

- `myproject/` - Main project directory
  - `settings.py` - Project settings
  - `urls.py` - Main URL configuration
- `core/` - Main application directory
  - `models.py` - Database models
  - `views.py` - View functions
  - `urls.py` - Application URL configuration
- `manage.py` - Django's command-line utility 