# Docker learning
🐳 CoderCo Challenge — Flask, Redis & Nginx with Docker
📘 Overview

This project is a containerized web application built using Flask, Redis, and Nginx, orchestrated through Docker Compose.
It demonstrates how to link multiple containers, manage environment variables, and scale services using Docker.

The app:

Serves a simple Flask web application.

Connects to Redis to count page visits.

Uses Nginx as a reverse proxy for traffic routing.

coderco-challenge/
│
├── count.py              # Flask application logic
├── docker-compose.yml    # Defines services (Flask, Redis, Nginx)
├── dockerfile            # Builds Flask app image
├── nginx.conf            # Nginx reverse proxy configuration
└── README.md             # This documentation

⚙️ Technologies Used

🐍 Python 3.8 (Flask)

🧠 Redis

🌐 Nginx

🐳 Docker & Docker Compose

🚀 How It Works
1. Flask Application (count.py)

The app exposes two routes:

/ → Welcome message

/count → Displays how many times the page has been visited

It connects to Redis to store and increment the visit count.

import os
from flask import Flask
import redis

app = Flask(__name__)

redis_host = os.getenv('REDIS_HOST', 'redis')
redis_port = int(os.getenv('REDIS_PORT', 6379))
r = redis.Redis(host=redis_host, port=redis_port)

@app.route('/')
def welcome():
    return 'Welcome to the CoderCo Container Challenge'

@app.route('/count')
def count():
    count = r.incr('visits')
    return f'This page has been visited {count} times.'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5002)

   2. dockerfile 

Defines how to build the Flask image:FROM python:3.8-slim
WORKDIR /app
COPY . .
RUN pip install flask redis
EXPOSE 5002
CMD ["python", "count.py"]

3. Docker Compose File (docker-compose.yml)

Handles multi-container setup:

version: '3.8'

services:
  web:
    build: .
    expose:
      - "5002"
    depends_on:
      - redis
    environment:
      - REDIS_HOST=redis
      - REDIS_PORT=6379

  redis:
    image: "redis:latest"
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data

  nginx:
    image: nginx:latest
    ports:
      - "5002:5002"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - web

volumes:
  redis-data:

Nginx Configuration (nginx.conf)  

🧠 How to Run the Project

Build and start all containers
docker-compose up --build

Access the app

Home page → http://localhost:5002

Counter page → http://localhost:5002/count

Scale the Flask service
docker-compose up --scale web=3 --build

Stop containers
docker-compose down

🧰 Useful Commands
docker ps                     # List running containers
docker-compose logs       # View Flask logs
docker exec -it <container> sh # Enter a running container
docker-compose up -d          # Run containers in detached mode
docker images                  # view all current images 
docker rmi                    # removes an image if no container is using it
docker network                # view all networks container are running on 


🧩 Key Takeaways

Containerized a Python Flask app with Redis as a key-value store

Used environment variables for dynamic configuration

Configured Nginx as a reverse proxy

Learned Docker Compose service orchestration

Practiced scaling and network linking between containers
