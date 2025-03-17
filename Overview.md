huskyCI is an open source tool that orchestrates security tests and centralizes all results into a database for further analysis and metrics. It can currently perform static security analysis in Python, Ruby, JavaScript, Golang, Java, and HCL. It can also audit repositories for secrets like AWS Secret Keys, Private SSH Keys, and many others.

## Supported analysis tools
- Gosec (Golang)
- Bandit (Python)
- Brakeman (Ruby)
- Safety (Python)
- Gitleaks (git)
- Tfsec (Terraform)
- Securitycodescan (C#)
- Semgrep (JavaScript, TypeScript, Lua)
- Trivy (C#, Java, C++, VBA)
- Osvscanner (Generic)

## Supported Infrastructures
- Kubernetes
- Docker
- Tsuru