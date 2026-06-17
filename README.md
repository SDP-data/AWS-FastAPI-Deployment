# AWS FastAPI Deployment

This project demonstrates the deployment of a FastAPI application on AWS EC2 using Docker and Ubuntu Linux.

## Technologies

- Python
- FastAPI
- Docker
- AWS EC2
- Ubuntu Linux

## Features

- REST API deployment
- Docker containerization
- Cloud infrastructure setup
- Security group configuration
- Public endpoint exposure

## Endpoint

GET /

Response:

{
    "message": "Hello from FastAPI on AWS!"
}

## Deployment Architecture

Client
↓
AWS EC2
↓
Docker Container
↓
FastAPI Application

## Future Improvements

- CI/CD with GitHub Actions
- Nginx reverse proxy
- HTTPS certificates
- Custom domain
- Database integration

## Live Deployment

FastAPI application successfully deployed on AWS EC2 using Docker.

Public Endpoint:

http://18.217.76.119:8000

![Deployment Screenshot](deployment_screenshot.png)
