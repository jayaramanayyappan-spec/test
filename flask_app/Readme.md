

1. Develop the Web Application (Python/Flask)

Goal: Create a minimal web server that can be run locally.

Create a Project Folder: On your MacBook, create a dedicated folder for your web app.

Bash
```
mkdir flask_app && cd flask_app

```
2. Set Up a Python Environment:

Bash
```
python3 -m venv venv
source venv/bin/activate
pip install Flask
```
3. Create the Application File (app.py):

Python
```
# app.py
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello_world():
    return '<h1>Hello from your Flask App inside Kubernetes!</h1>'

if __name__ == '__main__':
    # Run on 0.0.0.0 to be accessible outside the container
    app.run(host='0.0.0.0', port=5000, debug=True)

```

4. Create a requirements.txt file: This lists your project's dependencies.

Bash
```
pip freeze > requirements.txt
```
Test Locally: Run python app.py. Open your web browser and navigate to http://127.0.0.1:5000. You should see the "Hello" message. Stop the server with Ctrl+C.