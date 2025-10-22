VELSYNC_TASK_02
Task 2: Dockerized Flask App

What I Did:
For this task, I built a simple Flask app that says “Hello, Velsync!” and ran it inside a Docker container. This helped me practice containerizing Python apps and running them locally.

How It Works:

The app has one endpoint /

When you visit it in your browser, it shows: Hello, Velsync!

Steps I Completed:

Wrote the Flask app (app.py)

Created a Dockerfile to package the app in a container

Built the Docker image called velsync-task2

Ran the container locally on port 5000

Checked the app at http://localhost:5000

Files You’ll Find Here:

app.py → the Flask application

Dockerfile → container instructions

requirements.txt → Python dependencies

How to Run It Locally:
Open your terminal in this folder and type:

docker build -t velsync-task2 .
docker run -p 5000:5000 velsync-task2


Then open http://localhost:5000
 in your browser to see the app running.
