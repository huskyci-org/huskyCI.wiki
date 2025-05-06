# Integrating HuskyCI into the pipeline

Using HuskyCI is simple. Your stage script only needs to download and execute a binary (written in Go) called huskyci-client. This client will perform several requests to HuskyCI's API and act like a worker, regularly checking if all security tests have already finished and printing the results found to STDOUT.

## Environment Variables

The following environment variables must be set so that huskyci-client can properly communicate with the API:

- `HUSKYCI_CLIENT_REPO_URL` - The repository address of the project being tested.
- `HUSKYCI_CLIENT_REPO_BRANCH` - The name of the branch being tested.
- `HUSKYCI_CLIENT_API_ADDR` - The address of where the API is waiting for the huskyci-client to connect.
- `HUSKYCI_CLIENT_API_USE_HTTPS` - A boolean value to define if HTTPS is being used or not.
- `HUSKYCI_CLIENT_TOKEN` - Token authorization to check if that CI is allowed to perform tests.

## GitLab CI/CD | GitLab

It is highly recommended not hardcoding HuskyCI environment variables into your .gitlab-ci.yml file. The best option is using GUI interface and manually add them as follows:

![](https://huskyci.opensource.globo.com/img/gitlab-env-vars.png)

### Useful Tips

When setting up a stage in Gitlab CI/CD, there are a few interesting environment variables that can be used to help huskyci-client properly scan a particular branch (`$CI_COMMIT_REF_NAME`) and repository (`$CI_PROJECT_PATH`). If you would like to check all these variables you should check the [official Gitlab documentation](https://docs.gitlab.com/ee/ci/variables/predefined_variables.html).

- `HUSKYCI_CLIENT_REPO_URL`: `gitlab@gitlab.myorg.com:$CI_PROJECT_PATH.git`
- `HUSKYCI_CLIENT_REPO_BRANCH`: `$CI_COMMIT_REF_NAME`

### Code Example

```yaml
stages:
    - huskyCI

huskyCI:
    stage: huskyCI
    script:
        - wget $HUSKYCI_CLIENT_URL/huskyci-client
        - chmod +x huskyci-client
        - ./huskyci-client
```

# Integration Guides

HuskyCI can be integrated into various CI/CD platforms to automate security testing.

## GitLab CI/CD

1. Add the following stage to your `.gitlab-ci.yml`:

   ```yaml
   stages:
     - security

   huskyCI:
     stage: security
     script:
       - wget $HUSKYCI_CLIENT_URL/huskyci-client
       - chmod +x huskyci-client
       - ./huskyci-client
     variables:
       HUSKYCI_CLIENT_URL: "http://huskyci-client.example.com"
       HUSKYCI_CLIENT_API_ADDR: "http://huskyci-api.example.com"
       HUSKYCI_CLIENT_REPO_URL: "git@gitlab.example.com:$CI_PROJECT_PATH.git"
       HUSKYCI_CLIENT_REPO_BRANCH: "$CI_COMMIT_REF_NAME"
       HUSKYCI_CLIENT_API_USE_HTTPS: "false"
   ```

2. Add environment variables in GitLab's CI/CD settings.

## GitHub Actions

1. Create a `.github/workflows/huskyci.yml` file:

   ```yaml
   name: HuskyCI

   on:
     push:
       branches:
         - main

   jobs:
     security:
       runs-on: ubuntu-latest
       steps:
         - name: Checkout code
           uses: actions/checkout@v2
         - name: Run HuskyCI
           run: |
             wget $HUSKYCI_CLIENT_URL/huskyci-client
             chmod +x huskyci-client
             ./huskyci-client
           env:
             HUSKYCI_CLIENT_URL: "http://huskyci-client.example.com"
             HUSKYCI_CLIENT_API_ADDR: "http://huskyci-api.example.com"
             HUSKYCI_CLIENT_REPO_URL: "${{ github.repository }}"
             HUSKYCI_CLIENT_REPO_BRANCH: "${{ github.ref }}"
             HUSKYCI_CLIENT_API_USE_HTTPS: "false"
   ```

For more examples, visit the [HuskyCI Wiki](https://github.com/huskyci-org/huskyCI/wiki).

# Installing in my organization

## MongoDB

Set up a MongoDB using your desired OS/configuration (preferably secure 🐼).

## HuskyCI Kubernetes API

There's an official [HuskyCI API Server helm template](https://github.com/huskyci-org/helm-chart-huskyci-api) so you can deploy it in your K8s environment.

## HuskyCI Docker API (CentOS instructions)

**Install docker API:**
Install docker-engine:

```bash
yum install docker-engine
```

Create a docker service folder:

```bash
mkdir /etc/systemd/system/docker.service.d
```

Set these configuration into override.conf:

```bash
vim /etc/systemd/system/docker.service.d/override.conf
```

Add this content to override.conf:

```conf
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -H fd:// -H tcp://0.0.0.0:2376
```

Reload daemon:

```bash
systemctl daemon-reload
```

Restart docker:

```bash
systemctl restart docker.service
```

Test docker API locally:

```bash
curl localhost:2376/v1.24/version
```

### Securing your Docker API (recommended 🐼)

Create certificates folder:

```bash
mkdir /data/certs && cd /data/certs
```

Download create-certs.sh script from HuskyCI:

```bash
wget https://raw.githubusercontent.com/huskyci-org/huskyCI/master/deployments/scripts/create-certs.sh
```

Set environment variables with certificate's information:

```bash
echo 'export CERT_PASSPHRASE="mypassword$RANDOM"' > .env
echo 'export CERT_DOCKER_API_HOST="address.to.dockerapi.host"' >> .env
echo 'export CERT_HUSKYCI_HOST="address.to.huskyci.host"' >> .env
```

```bash
. .env
```

Create CA certificate:

```bash
chmod +x create-certs.sh

./create-certs.sh -m ca -pw $CERT_PASSPHRASE -t . -e 900
```

Create docker API server certificate:

```bash
./create-certs.sh -m server -h $CERT_DOCKER_API_HOST -pw $CERT_PASSPHRASE -t . -e 365
```

Create docker API client certificate:

```bash
./create-certs.sh -m client -h $CERT_HUSKYCI_HOST -pw $CERT_PASSPHRASE -t . -e 365
```

Update override.conf configuration:

```bash
vim /etc/systemd/system/docker.service.d/override.conf
```

Add this new content to override.conf:

```conf
[Service]
ExecStart=/usr/bin/dockerd --tlsverify --tlscacert=/data/certs/ca.pem --tlscert=/data/certs/server-cert.pem --tlskey=/data/certs/server-key.pem -H fd:// -H tcp://0.0.0.0:2376
```

Reload daemon:

```bash
systemctl daemon-reload
```

Restart docker:

```bash
systemctl restart docker.service
```

Test secure docker API locally:

```bash
curl -k https://localhost:2376/v1.24/version --cert /data/certs/client-cert.pem --key /data/certs/client-key.pem --cacert /data/certs/ca.pem
```

You need now to save ca.pem, client-key.pem and client-cert.pem to be used in HuskyCI host so it can connect to docker API securely! 🔒

## Pulling images

After setting up HuskyCI Docker API, you can pull [HuskyCI images](https://hub.docker.com/u/huskyci) into this host or let HuskyCI do this automatically when receiving first requests (may take some time). If you prefer the first strategy, use the following commands:

```bash
docker pull huskyci/enry

docker pull huskyci/bandit

docker pull huskyci/safety

docker pull huskyci/brakeman

docker pull huskyci/gosec

docker pull huskyci/trivy

docker pull huskyci/tfsec

docker pull huskyci/securitycodescan

docker pull huskyci/gitauthors

docker pull huskyci/gitleaks

docker pull huskyci/osvscanner

docker pull huskyci/semgrep
```

## HuskyCI API ([tsuru](https://github.com/tsuru/tsuru) PaaS instructions)

Go to huskyCI folder:

```bash
cd $GOPATH/src/github.com/huskyci-org/huskyCI
```

Copy certificates generated into api folder:

```bash
cp $MYCERTFOLDER/{ca.pem,client-key.pem,client-cert.pem} api/
```

Rename client-key.pem and client-cert.pem so huskyCI can read the right files when deploying:

```bash
mv client-key.pem key.pem
```

```bash
mv client-cert.pem cert.pem
```

Build huskyCI:

```bash
make build
```

Create a new Tsuru app:

```bash
tsuru app-create huskyCI go 
```

Set all environment variables needed ([complete list](https://github.com/huskyci-org/huskyci/wiki/API-Environment-Variables)):

```bash
tsuru env-set MONGO_HOST=urlto.mongo.com -p
```

If you want HuskyCI to use HTTPS, generate `api-tls-cert.pem` and `api-tls-key.pem` before deploying. Also, you should set `HUSKY_API_ENABLE_HTTPS` environment variable to true.

If you've decided to use the Docker API secure method mentioned above, you need to set these environment variables with the commands below:

```bash
tsuru env-set -p -a <my-app's-name> HUSKYCI_DOCKERAPI_CERT_FILE_VALUE="$(cat /path/to/my/file)"
tsuru env-set -p -a <my-app's-name> HUSKYCI_DOCKERAPI_CERT_KEY_VALUE ="$(cat /path/to/my/file)"
tsuru env-set -p -a <my-app's-name> HUSKYCI_DOCKERAPI_CERT_CA_VALUE ="$(cat /path/to/my/file)"
```

Deploy HuskyCI in tsuru (HTTP):

```bash
tsuru app-deploy -a huskyCI api/huskyci api/config.yaml Procfile
```

Deploy HuskyCI in Tsuru (HTTPS enabled):

```bash
tsuru env-set -p -a <my-app's-name> HUSKYCI_DOCKERAPI_API_TLS_CERT_VALUE ="$(cat /path/to/my/file)"
tsuru env-set -p -a <my-app's-name> HUSKYCI_DOCKERAPI_API_TLS_KEY_VALUE ="$(cat /path/to/my/file)"
tsuru app-deploy -a huskyCI api/huskyci api/config.yaml Procfile
```

## HuskyCI Client ([tsuru](https://github.com/tsuru/tsuru) PaaS instructions)

Build client locally (Linux binary):

```bash
make build-client-linux
```

Create a static Tsuru app:

```bash
tsuru app-create huskyCI-client static 
```

Deploy HuskyCI client in Tsuru:

```bash
tsuru app-deploy -a huskyCI-client huskyci-client
```

## Developer's CI

Ask kindly 🐼 your development team to add a new stage into their project's CI (`.gitlab-ci.yml` example):

```yaml
stages:
  - huskyCI

huskyCI:
    stage: huskyCI
    variables:
        HUSKYCI_CLIENT_URL: http://urlto.huskyci-client
        HUSKYCI_CLIENT_API_ADDR: http://urlto.huskyci-API
        HUSKYCI_CLIENT_REPO_URL: gitlab@gitlab.YOURORG.com:$CI_PROJECT_PATH.git
        HUSKYCI_CLIENT_REPO_BRANCH: $CI_COMMIT_REF_NAME
        HUSKYCI_CLIENT_API_USE_HTTPS: "false"
    script:
        - wget $HUSKYCI_CLIENT_URL/huskyci-client
        - chmod +x huskyci-client
        - ./huskyci-client
```

# Integrating with SonarQube

![image](https://github.com/user-attachments/assets/0a7dbcbb-6ad7-423c-8395-1bb2e3dc960c)

## Settings

HuskyCI can export its output to [SonarQube](https://www.sonarqube.org/) using CI artifacts. It is very important to mention that HuskyCI's stage should be executed prior to the SonarQube's stage:

![image](https://github.com/user-attachments/assets/81a2c9bf-cb50-45fa-92b5-692a184d2229)

### sonar-project.properties

Add to the `sonar-project.properties` file the `sonar.externalIssuesReportPaths` flag to `./huskyCI/sonarqube.json` so that SonarQube can consume HuskyCI JSON output:

```conf
sonar.externalIssuesReportPaths=./huskyCI/sonarqube.json
```

### .gitlab-ci.yaml (Gitlab CI)

If you are using Gitlab CI, we can use the artifacts configuration to let HuskyCI generate the `sonarqube.json` file so that SonarQube can consume it:

```yaml
artifacts:
    when: always # If a vulnerability is found, the CI will fail and the artifact will not be dropped into the pipeline. To overcome this, we must set the flag `always` here.
    paths:
      - huskyCI # Is the folder in which sonarqube.json is generated and should be available for others stages.


The final .gitlab-ci.yaml configuration to have both HuskyCI and SonarQube run is the following:

stages:
  - huskyCI
  - sonar-stage

huskyCI: 
  stage: huskyCI
  image: "golang:1.13-alpine"
  before_script:
    - ""
  variables: # use your org configuration
    HUSKYCI_CLIENT_URL: https://huskyci-client.YOURORG.com 
    HUSKYCI_CLIENT_API_ADDR: https://huskyci.YOURORG.com
    HUSKYCI_CLIENT_REPO_URL: gitlab@gitlab.YOURORG.com:$CI_PROJECT_PATH.git
    HUSKYCI_CLIENT_REPO_BRANCH: $CI_COMMIT_REF_NAME
    HUSKYCI_CLIENT_API_USE_HTTPS: "true"
  script:
    - wget $HUSKYCI_CLIENT_URL/huskyci-client
    - chmod +x huskyci-client
    - ./huskyci-client
  allow_failure: true
  artifacts:
    when: always
    paths:
      - huskyCI

sonar: # use your org configuration
  stage: sonar-stage
  image: "YOURORG:sonar-image"
  script:
    - sonar-scanner
```

# Handling false positives

Vulnerabilities may fail your CI pipeline even if you consider them as false positives. This section will guide you to overcome this situation when handling issues.

## .huskyignore

A file named `.huskyignore` can be placed on your project's root directory to be read and have it's contents ignored by a HuskyCI analysis. To create this file, you can follow the example below:

The `.huskyignore` file is used by HuskyCI to define which folders and files should be ignored during the tool's execution.

When configuring the .huskyignore, only the folders "vendor", "vendors", "tests", "test", "scripts", "script", "doc", and "docs" are allowed to be ignored. To do this, you should create a file named `.huskyignore` in the root directory of your project. Within this file, list the folders that will be excluded from analysis. Additionally, if you wish to ignore specific folders or files, you can do so by following the format `folder/specific-folder` or `folder/file.json`.

```conf
[HuskyCI-Ignore]

# Folders to be ignored
vendor
scripts
doc

# Specific folders or files to be ignored
doc/arquivos
scripts/arquivo.json
```

Remember to replace `doc/files` and `scripts/file.json` with the actual paths of the files you want to exclude. Additionally, ensure to keep the `.huskyignore` updated as your project evolves, adding or removing folders and files as necessary.

When configuring the `.huskyignore`, be careful not to include extra spaces or disallowed characters in the folder or file names. This will ensure that the configuration is correctly interpreted by HuskyCI during execution.

## False positives generated by GitLeaks

### .[gitleaks](https://github.com/zricethezav/gitleaks).toml

As HuskyCI uses gitleaks to audit git repositories for secrets, a .gitleaks.toml file can be used to add an allow list when needed. To do that, simply add this file into the root of your repository, as the following example:

```conf
title = "huskyCI gitleaks config"
[whitelist]
files = [
    "(.*?)(jpg|gif|doc|pdf|bin)$",
    "^vendor/(.*?)$",
    ".gitleaks.toml",
]
commits = [
    "444f28d5437ad3127702bf1b0779ae6cd00ab146",
]
```

### Files

The following examples can be used to include files into the allow list using regex, as follows:

```conf
files = [
    "(.*?)(jpg|gif|doc|pdf|bin)$",
    "^vendor/(.*?)$",
    ".gitleaks.toml",
]
```

- `(.*?)(jpg|gif|doc|pdf|bin)$` will not consider any file that has these specific extensions.
- `^vendor/(.*?)$` will not consider any file inside the vendor/ folder.
- `.gitleaks.toml` will not consider this particular file into the scan.

### Commits

The following example can used to include a particular commit into the allow list, as follows:

```conf
commits = [
    "444f28d5437ad3127702bf1b0779ae6cd00ab146",
]
```

### Example

Imagine that you have a `connect.go` file in your git repository with the commit hash `444f28d5437ad3127702bf1b0779ae6cd00ab146`:

```go
func ConnectDB() error {

    username := "root"
    password := "*hb123:0l"
    host := "http://myinternal.url.to.host"
    port := "3360"

    err := mongoConnect(username, password, host, port)

    return err
}
```

After mitigating the vulnerability by invalidating the password, using a new one, and adding environment variables logic, your new code can look like this:

```go
func ConnectDB() error {

    username :=  os.Getenv("DB_USER")
    password := os.Getenv("DB_PASSWORD")
    host := os.Getenv("DB_HOST")
    port := os.Getenv("DB_PORT")

    err := mongoConnect(username, password, host, port)

    return err
```

When running HuskyCI again, you may realize that [gitleaks](https://github.com/zricethezav/gitleaks) will still fail your CI, because the old commit `444f28d5437ad3127702bf1b0779ae6cd00ab146` stills has credentials in it.

The point is: you should NOT whitelist the connect.go file into .gitleaks.toml! By doing that, any new hardcoded passwords in this file will not be checked anymore. The correct way is to add the commit itself:

```conf
title = "huskyCI gitleaks config"
[whitelist]
commit = [
    "444f28d5437ad3127702bf1b0779ae6cd00ab146",
]
```

# Accessing internal repositories

If you're trying to run HuskyCI inside your internal remote and has been facing some difficulties along the way, this section will guide you on how to overcome it.

## GoSec

If the project you're trying to analyze has internal dependencies, is written in GoLang and does not have a Vendor folder, you might face an Error Cloning error.

This error is caused due to the way GoSec fetches it's dependencies through the go get command, which, by default, uses HTTPS for cloning.

In order to overcome this issue, HuskyCI has 2 environment variables to "force" go get to do it's cloning through SSH with the user's key. It's important to notice that no extra key is needed, only the one provided to HuskyCI's API (the key must have access to the desired repository and should already have been set).

An example on how the environment variables should be set is as follows:

```conf
HUSKYCI_API_GIT_SSH_URL=gitlab@gitlab.example.com
HUSKYCI_API_GIT_URL_TO_SUBSTITUTE=https://gitlab.example.com/
```

Note: If one of the environment variables is filled but the other is not, being left empty or not set, both will be set by HuskyCI as being empty.

Now, you should be able to run HuskyCI with the internal remote you desire.
