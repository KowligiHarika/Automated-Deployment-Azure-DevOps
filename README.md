# Automated Deployment Using Azure DevOps

🚀 **Live Demo:** https://automated-deployment-azure-devops.onrender.com

A small Flask API plus an Azure Pipelines YAML definition that installs dependencies, runs automated tests and publishes a build artifact.

## Run locally
1. Install Python 3.10+.
2. Create/activate a virtual environment.
3. Run `pip install -r requirements-dev.txt`.
4. Run tests with `pytest -q`.
5. Start the API with `python app.py`.
6. Visit `http://127.0.0.1:8000/` and `http://127.0.0.1:8000/health`.

## Set up the Azure DevOps pipeline
1. Push this project to a GitHub repository.
2. Create an Azure DevOps organization/project.
3. In Pipelines, create a new pipeline and connect the GitHub repository.
4. Select **Existing Azure Pipelines YAML file** and choose `/azure-pipelines.yml`.
5. Run the pipeline. It should install dependencies, run pytest, and publish the artifact.

## Optional Azure Web App deployment
Create an Azure App Service only if you need a real deployment. Add an Azure Resource Manager service connection in Azure DevOps and configure an `AzureWebApp@1` task. Keep credentials in secure service connections/variable groups, never in YAML or GitHub.

**Cost note:** Azure DevOps pipeline usage and Azure hosting have plan limits and may incur charges. Check current pricing/parallel-job availability before enabling hosted agents or provisioning an App Service. This repository provides the CI pipeline; deployment is intentionally an optional next step.
