# Getting Started

This guide will help you set up HuskyCI locally and run your first security analysis.

## Prerequisites

1. **Docker** and **Docker Compose** installed.
2. **Golang** installed:
   - Debian-based Linux: `sudo apt install golang-go`
   - macOS: `brew install golang`

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/huskyci-org/huskyCI.git
   cd huskyCI
   ```

2. Install dependencies:

   ```bash
   make install
   ```

3. Start the environment:

   ```bash
   make compose
   ```

## Running a Security Analysis

1. Set up environment variables:

   ```bash
   export HUSKYCI_CLIENT_REPO_URL="https://github.com/huskyci-org/huskyCI.git"
   export HUSKYCI_CLIENT_REPO_BRANCH="master"
   export HUSKYCI_CLIENT_API_ADDR="http://localhost:8888"
   export HUSKYCI_CLIENT_API_USE_HTTPS="false"
   export HUSKYCI_CLIENT_TOKEN="{YOUR_TOKEN_HERE}"
   ```

2. Run the client:

   ```bash
   make run-client
   ```

3. View results in the terminal.

## Troubleshooting

- **Docker not running**: Ensure Docker is installed and the daemon is running.
- **API not reachable**: Verify `HUSKYCI_CLIENT_API_ADDR` and check Docker logs for errors.

For more details, visit the [HuskyCI Wiki](https://github.com/huskyci-org/huskyCI/wiki).