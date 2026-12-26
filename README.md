# Automated Deployment Using Azure DevOps

A small Flask API and Azure Pipelines YAML pipeline for installing dependencies, running automated tests, and publishing a build artifact.

## Live demo
The Flask sample is hosted on Render: https://automated-deployment-azure-devops.onrender.com

## Run locally
1. Install Python 3.10+.
2. Create and activate a virtual environment.
3. Install development dependencies: `pip install -r requirements-dev.txt`.
4. Run tests: `pytest -q`.
5. Start the API: `python app.py`.
6. Visit `/` and `/health` on `http://127.0.0.1:8000`.

## Set up Azure Pipelines
1. Create an Azure DevOps organization and project.
2. Connect this GitHub repository in Pipelines.
3. Choose the existing YAML file `/azure-pipelines.yml`.
4. Run the pipeline and review its test and artifact steps.

**Important:** The Render URL hosts the sample Flask app; it does not mean this repository has been deployed to Azure. An actual Azure App Service release requires a configured Azure service connection and deployment stage. Keep credentials in secure service connections or secret variables, never in source control. Check Azure pricing and usage limits before provisioning resources.
