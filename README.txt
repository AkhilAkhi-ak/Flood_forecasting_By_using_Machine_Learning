FLOOD FORECASTING - LOGIN AND IMAGE UPDATE

The opening page, login page and signup page now follow the report's page 59 layout: red heading, dark background, white framed panel, dark navigation and flood photo cropped from the report. Signup fields are Username, Password, Contact No, Gender, Email ID and Address. Login uses username and password. Successful login opens the project dashboard.

SETUP in VS Code terminal (inside folder containing manage.py):
1. Activate your virtual environment.
2. python -m pip install -r requirements.txt
3. python manage.py makemigrations floodapp
4. python manage.py migrate
5. python manage.py runserver
6. Open http://127.0.0.1:8000/

If you already created the database, still run makemigrations and migrate. The ML data is synthetic demo data, not verified historic flood data and not for emergency use.
