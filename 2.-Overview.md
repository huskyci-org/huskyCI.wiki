HuskyCI is an open-source tool that orchestrates security tests and centralizes results into a database for further analysis. It integrates seamlessly into CI pipelines, enabling developers to identify and address vulnerabilities early.

## Key Features

- Multi-language support: Python, Ruby, JavaScript, Golang, Java, HCL, and more.
- Secrets detection: Audit repositories for sensitive information like AWS keys and SSH private keys.
- Integration-ready: Works seamlessly with CI/CD pipelines like GitLab CI/CD.
- Extensible: Add new tools and customize configurations.
- Infrastructure support: Compatible with Docker and Kubernetes.

## Architecture

HuskyCI consists of two main components:

1. **HuskyCI Client**: A lightweight CLI tool that initiates security scans and communicates with the API server.
2. **HuskyCI API Server**: Orchestrates security tests, manages results, and provides an interface for the client.

![Architecture Diagram](https://github.com/user-attachments/assets/e97318db-4b0a-46ef-aa9c-fa06b9c64752)

## Learn More

- [Supported Tools](https://github.com/huskyci-org/huskyCI/wiki/Supported-Tools)
- [Supported Infrastructures](https://github.com/huskyci-org/huskyCI/wiki/Supported-Infrastructures)