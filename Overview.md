## The tool

huskyCI is an open source tool that orchestrates security tests and centralizes all results into a database for further analysis and metrics. It can currently perform static security analysis in Python, Ruby, JavaScript, Golang, Java, and HCL. It can also audit repositories for secrets like AWS Secret Keys, Private SSH Keys, and many others.

The tool consists of two components: the **HuskyCI Client** and the **Husky CI API Server**. The HuskyCI Clilent initiates tests, while the HuskyCI API Server orchestrates them.

In a Kubernetes environment, the tool diagram can be understood as it follows:
![image](https://github.com/user-attachments/assets/e97318db-4b0a-46ef-aa9c-fa06b9c64752)

## Supported analysis tools
- Gosec (Golang)
- Bandit (Python)
- Brakeman (Ruby)
- Safety (Python)
- Gitleaks (git)
- Tfsec (Terraform)
- Securitycodescan (C#)
- Semgrep (JavaScript, TypeScript, Lua)
- Security Code Scan (C#, VB.NET)
- Osvscanner (Generic)

## Supported Infrastructures
- Kubernetes
- Docker
- Tsuru