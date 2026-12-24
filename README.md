# jyogheware
learning repository
# CI/CD Final Project

## Project Name
CI/CD Pipeline Implementation Using GitHub Actions, Tekton, and OpenShift

## Project Description
This project is part of the Coursera CI/CD Final Project.

The objective of this project is to implement a complete
Continuous Integration and Continuous Deployment (CI/CD)
pipeline using GitHub Actions, Tekton, and OpenShift.

The project demonstrates automated code validation,
unit testing, pipeline execution, and application deployment.

## Technologies Used
- Git and GitHub
- GitHub Actions
- Python
- flake8 for code linting
- nose for unit testing
- Tekton Pipelines
- Red Hat OpenShift
- YAML

## Project Objectives
1. Create and configure a GitHub repository.
2. Implement GitHub Actions workflows.
3. Configure automated linting using flake8.
4. Configure automated unit testing using nose.
5. Create Tekton pipeline tasks.
6. Configure PersistentVolumeClaim (PVC) in OpenShift.
7. Execute CI/CD pipelines.
8. Deploy an application using OpenShift.
9. Verify pipeline execution and application logs.

## GitHub Actions Workflow
The GitHub Actions workflow is defined in:

.github/workflows/workflow.yml

The workflow includes:
- Source code checkout
- Python environment setup
- Dependency installation
- Code linting using flake8
- Unit testing using nose

## Tekton Pipeline
Tekton is used to manage CI/CD tasks in OpenShift.

The task definitions are stored in:

.tekton/tasks.yml

## OpenShift Deployment
OpenShift is used for application deployment
and CI/CD pipeline execution.

The project includes:
- PersistentVolumeClaim configuration
- Pipeline execution
- Application deployment
- Application log verification

## Expected Outcome
A CI/CD pipeline that automatically validates code,
runs unit tests, and supports application deployment
using GitHub Actions, Tekton, and OpenShift.

## Author
Jyotsna Gheware

## Course
Coursera - CI/CD Final Project
