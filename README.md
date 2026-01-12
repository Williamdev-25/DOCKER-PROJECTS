# My First Docker Project

This project contains a simple Python application containerized using Docker. I built this to learn the basics of how Docker images are constructed.

## The Dockerfile Explained
I used the following instructions to build my environment:

* [cite_start]**FROM python:3.9-slim**: Used a lightweight version of Python 3.9 as the base.
* [cite_start]**WORKDIR /app**: Created a specific folder inside the container to keep things organized.
* [cite_start]**COPY requirements.txt .**: Moved my list of dependencies into the container.
* [cite_start]**RUN pip install...**: Installed all necessary Python libraries without saving unnecessary cache files.
* [cite_start]**COPY app.py .**: Copied my actual Python script into the image.
* [cite_start]**EXPOSE 5000**: Noted that the app listens on port 5000[cite: 1, 3].
* [cite_start]**CMD ["python", "app.py"]**: Set the default command to run my app when the container starts.

## How to Run This Project
1. **Build the image:**
   `docker build -t my-python-app .`
2. **Run the container:**
   `docker run -p 8080:5000 my-python-app`
