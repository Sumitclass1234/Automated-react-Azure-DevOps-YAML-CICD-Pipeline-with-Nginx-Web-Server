# Automated-react-Azure-DevOps-YAML-CICD-Pipeline-with-Nginx-Web-Server
Automated React NextOps Frontend Build and Deployment on Azure Ubuntu VM Using Azure DevOps YAML CI/CD Pipeline with Nginx Web Server//
# NextOps Frontend – Azure VM CI/CD Deployment

## Project Overview
End-to-end deployment of a React frontend application to an Ubuntu Azure Virtual Machine using Azure DevOps YAML CI/CD pipelines and Nginx.

## Architecture

GitHub / Azure Repos → Azure DevOps Pipeline → Node.js 22 → npm Install → React Build → Publish Artifact → Download Artifact → SSH/SFTP Deployment → Azure Ubuntu VM → Nginx → Live Frontend

## Technologies
- Microsoft Azure Virtual Machine (Ubuntu)
- Azure DevOps YAML Pipelines
- Azure Repos and Git
- Node.js 22 and npm
- React / TypeScript
- SSH Service Connection
- Nginx Web Server
- Linux Administration
- CI/CD Automation

## Deployment Process
1. Checkout application source code.
2. Install Node.js 22.
3. Install npm dependencies.
4. Build the React frontend.
5. Publish build artifacts.
6. Download pipeline artifacts.
7. Copy frontend files to `/var/www/html` using SSH/SFTP.
8. Validate Nginx configuration.
9. Reload Nginx.
10. Access the deployed application through the Azure VM public IP.

## Azure VM Details
- Operating System: Ubuntu Linux
- Web Server: Nginx
- Deployment Directory: `/var/www/html`
- Deployment Method: Azure DevOps SSH/SFTP

## Application URL
http://172.174.209.76

## Key Learning Outcomes
- Created an end-to-end CI/CD pipeline.
- Configured a self-hosted Azure DevOps agent.
- Configured SSH-based deployment to an Azure VM.
- Automated frontend build and artifact management.
- Deployed a React application using Nginx.
- Troubleshot Linux permissions and Nginx configuration issues.

**Note:** Azure credentials, private keys, passwords, and environment secrets must not be committed to GitHub.
