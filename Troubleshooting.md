# Troubleshooting

This page provides solutions to common issues encountered while using HuskyCI.

## Docker Issues

### Docker Daemon Not Running

Ensure Docker is installed and the daemon is running:

```bash
sudo systemctl start docker
```

### API Not Reachable

- Verify the `HUSKYCI_CLIENT_API_ADDR` environment variable.
- Check Docker logs for errors:

  ```bash
  docker logs huskyCI_API
  ```

## Environment Variable Errors

### Missing Variables

Ensure all required environment variables are set. Refer to the [Environment Variables Guide](https://github.com/huskyci-org/huskyCI/wiki/3.-Getting-Started.md).

## Security Test Failures

### Tool Not Found

Ensure the required Docker images are pulled:

```bash
make build-containers
```

For additional help, visit the [HuskyCI Wiki](https://github.com/huskyci-org/huskyCI/wiki).
