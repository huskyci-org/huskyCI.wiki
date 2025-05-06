# Supported Infrastructures

HuskyCI supports the following infrastructures for running security tests:

## Docker

HuskyCI can run security tests in isolated Docker containers. This is the default setup and is ideal for local environments or small-scale deployments.

## Kubernetes

HuskyCI can be deployed in a Kubernetes cluster for scalability and high availability. Use the [HuskyCI Helm Chart](https://github.com/huskyci-org/helm-chart-huskyci-api) to simplify deployment.

## Tsuru

HuskyCI integrates with the Tsuru PaaS platform, allowing you to deploy the API server and client as Tsuru apps.

For setup instructions, visit the [Installation Guide](https://github.com/huskyci-org/huskyCI/wiki/3.-Getting-Started.md).
