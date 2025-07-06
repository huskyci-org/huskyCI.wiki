# Routes

Healthcheck:

- [`GET /healthcheck`](https://github.com/huskyci-org/huskyCI/wiki/5.-API#get-healthckeck): returns API health status

Version:

- [`GET /version`](https://github.com/huskyci-org/huskyCI/wiki/5.-API#get-version): returns API version

Analysis:

- [`GET /analysis/:id`](https://github.com/huskyci-org/huskyCI/wiki/5.-API#get-analysisid): gets an analysis given its id (RID)
- [`POST /analysis`](https://github.com/huskyci-org/huskyCI/wiki/5.-API#post-analysis): creates a new analysis

SecurityTest:

- [`POST /securitytest`](https://github.com/huskyci-org/huskyCI/wiki/5.-API#post-securitytest): creates a new security test
Repository:

Repository:

- [`POST /repository`](https://github.com/huskyci-org/huskyCI/wiki/5.-API#post-repository): creates a new repository

## GET /healthckeck

```bash
curl -i localhost:8888/healthcheck
```

200 OK

```bash
WORKING
```

## GET /version

```bash
curl -i localhost:8888/version
```

200 OK

```json
{
    "date":"2019-04-05",
    "version":"0.1.2"
}
```

## GET /analysis/:id

```bash
curl -i localhost:8888/analysis/Ym3CjUl3H9nfaHbhaeXuEz7ILBtXiP0J
```

200 OK

```json
{
  "RID": "Ym3CjUl3H9nfaHbhaeXuEz7ILBtXiP0J",
  "repositoryURL": "https://github.com/huskyci-org/huskyCI.git",
  "repositoryBranch": "poc-golang-gosec",
  "commitAuthors": [
    "husky_test@example.com"
  ],
  "status": "finished",
  "result": "failed",
  "errorFound": "",
  "containers": [
    {
      "CID": "db850be381bf1dd27a63b8a16ea807d53faa4e1edfe21c8c115e421f806e75c1",
      "securityTest": {
        "name": "gitauthors",
        "image": "huskyci/gitauthors",
        "imageTag": "2.18.1",
        "cmd": "mkdir -p ~/.ssh &&\necho 'GIT_PRIVATE_SSH_KEY' > ~/.ssh/huskyci_id_rsa &&\nchmod 600 ~/.ssh/huskyci_id_rsa &&\necho \"IdentityFile ~/.ssh/huskyci_id_rsa\" >> /etc/ssh/ssh_config &&\necho \"StrictHostKeyChecking no\" >> /etc/ssh/ssh_config &&\ngit clone %GIT_REPO% code --quiet 2> /tmp/errorGitCloneEnry\ncd code\ngit checkout %GIT_BRANCH% --quiet\nif [ $? -eq 0 ]; then\n  for i in $(git log origin/master.. --pretty=\"%ae\" | sort -u); do\n    jsonMiddle=\"\\\"$i\\\",$jsonMiddle\"\n  done\n  length=${#jsonMiddle}\n  endindex=$(expr $length - 1)\n  authors=\"${jsonMiddle:0:$endindex}\"\n  echo \"{\\\"authors\\\":[$authors]}\"\nelse\n  echo \"ERROR_CLONING\"\n  cat /tmp/errorGitCloneEnry\nfi\n",
        "type": "Generic",
        "language": "",
        "default": true,
        "timeOutSeconds": 60
      },
      "cStatus": "finished",
      "cOutput": "{\"authors\":[\"husky_test@example.com\"]}\r\n",
      "cResult": "passed",
      "cInfo": "No issues found.",
      "startedAt": "2019-12-11T17:06:42.404Z",
      "finishedAt": "2019-12-11T17:07:58.622Z"
    },
    {
      "CID": "2f873c5516fa58a30624ccaca3a86566b69dff7fa60d5bda1093875202891fb9",
      "securityTest": {
        "name": "gitleaks",
        "image": "huskyci/gitleaks",
        "imageTag": "2.1.0",
        "cmd": "mkdir -p ~/.ssh &&\necho 'GIT_PRIVATE_SSH_KEY' > ~/.ssh/huskyci_id_rsa &&\nchmod 600 ~/.ssh/huskyci_id_rsa &&\necho \"IdentityFile ~/.ssh/huskyci_id_rsa\" >> /etc/ssh/ssh_config &&\necho \"StrictHostKeyChecking no\" >> /etc/ssh/ssh_config &&\ngit clone -b %GIT_BRANCH% --single-branch %GIT_REPO% code --quiet 2> /tmp/errorGitCloneGitleaks\nif [ $? -eq 0 ]; then\n    touch /tmp/results.json\n    $(which gitleaks) --log=warn --report=/tmp/results.json --repo-path=./code --repo-config > /tmp/errorGitleaks\n    if [ $? -eq 2 ]; then\n        echo -n 'ERROR_RUNNING_GITLEAKS'\n        cat /tmp/errorGitleaks\n    else\n        jq -j -M -c . /tmp/results.json\n    fi\nelse\n    echo \"ERROR_CLONING\"\n    cat /tmp/errorGitCloneGitleaks\nfi\n",
        "type": "Generic",
        "language": "",
        "default": true,
        "timeOutSeconds": 360
      },
      "cStatus": "finished",
      "cOutput": "",
      "cResult": "passed",
      "cInfo": "No issues found.",
      "startedAt": "2019-12-11T17:06:42.399Z",
      "finishedAt": "2019-12-11T17:08:04.681Z"
    },
    {
      "CID": "8eda196517b06aad3e935f2a4db06ca0562db120ec354138a64054360f0bf1d5",
      "securityTest": {
        "name": "gosec",
        "image": "huskyci/gosec",
        "imageTag": "v2.1.0",
        "cmd": "mkdir -p ~/.ssh &&\necho 'GIT_PRIVATE_SSH_KEY' > ~/.ssh/huskyci_id_rsa &&\nchmod 600 ~/.ssh/huskyci_id_rsa &&\necho \"IdentityFile ~/.ssh/huskyci_id_rsa\" >> /etc/ssh/ssh_config &&\necho \"StrictHostKeyChecking no\" >> /etc/ssh/ssh_config &&\ncd src\ngit clone -b %GIT_BRANCH% --single-branch %GIT_REPO% code --quiet 2> /tmp/errorGitCloneGosec\nif [ $? -eq 0 ]; then\n  cd code\n  touch results.json\n  $(which gosec) -quiet -fmt=json -log=log.txt -out=results.json ./... 2> /dev/null\n  jq -j -M -c . results.json\nelse\n  echo \"ERROR_CLONING\"\n  cat /tmp/errorGitCloneGosec\nfi\n",
        "type": "Language",
        "language": "Go",
        "default": true,
        "timeOutSeconds": 360
      },
      "cStatus": "finished",
      "cOutput": "{\"Golang errors\":{\"/go/src/code/api/server.go\":[{\"line\":20,\"column\":42,\"error\":\"Healthcheck not declared by package routes\"}]},\"Issues\":[{\"severity\":\"MEDIUM\",\"confidence\":\"HIGH\",\"rule_id\":\"G501\",\"details\":\"Blacklisted import crypto/md5: weak cryptographic primitive\",\"file\":\"/go/src/code/api/util/util.go\",\"code\":\"\\\"crypto/md5\\\"\",\"line\":\"4\"},{\"severity\":\"MEDIUM\",\"confidence\":\"HIGH\",\"rule_id\":\"G401\",\"details\":\"Use of weak cryptographic primitive\",\"file\":\"/go/src/code/api/util/util.go\",\"code\":\"md5.New()\",\"line\":\"23\"},{\"severity\":\"LOW\",\"confidence\":\"HIGH\",\"rule_id\":\"G104\",\"details\":\"Errors unhandled.\",\"file\":\"/go/src/code/api/util/util.go\",\"code\":\"io.WriteString(h, s)\",\"line\":\"24\"}],\"Stats\":{\"files\":3,\"lines\":68,\"nosec\":0,\"found\":3}}",
      "cResult": "failed",
      "cInfo": "Issues found.",
      "startedAt": "2019-12-11T17:06:42.4Z",
      "finishedAt": "2019-12-11T17:10:36.036Z"
    }
  ],
  "startedAt": "2019-12-11T17:06:07.359Z",
  "finishedAt": "2019-12-11T17:10:36.036Z",
  "codes": [
    {
      "language": "Go",
      "files": [
        "api/routes/healthcheck.go",
        "api/server.go",
        "api/util/util.go",
        "api/util/util_suite_test.go",
        "api/util/util_test.go"
      ]
    }
  ],
  "huskyciresults": {
    "goresults": {
      "gosecoutput": {
        "lowvulns": [
          {
            "language": "Go",
            "securitytool": "GoSec",
            "severity": "LOW",
            "confidence": "HIGH",
            "file": "/go/src/code/api/util/util.go",
            "line": "24",
            "code": "io.WriteString(h, s)",
            "details": "Errors unhandled."
          }
        ],
        "mediumvulns": [
          {
            "language": "Go",
            "securitytool": "GoSec",
            "severity": "MEDIUM",
            "confidence": "HIGH",
            "file": "/go/src/code/api/util/util.go",
            "line": "4",
            "code": "\"crypto/md5\"",
            "details": "Blacklisted import crypto/md5: weak cryptographic primitive"
          },
          {
            "language": "Go",
            "securitytool": "GoSec",
            "severity": "MEDIUM",
            "confidence": "HIGH",
            "file": "/go/src/code/api/util/util.go",
            "line": "23",
            "code": "md5.New()",
            "details": "Use of weak cryptographic primitive"
          }
        ]
      }
    },
    "pythonresults": {
      "banditoutput": {},
      "safetyoutput": {}
    },
    "rubyresults": {
      "brakemanoutput": {}
    },
    "javaresults": {
      "spotbugsoutput": {}
    },
    "genericresults": {
      "gitleaksoutput": {}
    }
  }
}
```

400 Bad Request

```json
{"error":"invalid RID","success":false}
```

404 Not Found

```json
{"error":"analysis not found","success":false}
```

500 Internal Server Error

```json
{"error":"internal error","success":false}
```

## POST /analysis

```bash
curl -i -H "Content-Type: application/json" -d '{"repositoryURL":"https://github.com/huskyci-org/huskyCI.git","repositoryBranch":"master"}' http://localhost:8888/analysis
```

201 Created

```json
{"error":"none","success":true}
```

400 Bad Request

```json
{"error":"invalid repository JSON","success":false}
```

```json
{"error":"invalid repository URL","success":false}
```

```json
{"error":"invalid repository branch","success":false}
```

409 Conflict

```json
{"error":"an analysis is already in place for this URL and branch","success":false}
```

500 Internal Server Error

```json
{"error":"internal error","success":false}
```

## POST /securitytest

```bash
curl -i -H "Content-Type: application/json" -d '{"name":"newSecTest", "image":"huskyci/new","cmd":"whoami", "language":"JavaScript", "default":true, "timeOutSecods":60}' http://localhost:8888/securitytest
```

201 Created

```json
{"error":"none","success":true}
```

400 Bad Request

```json
{"error":"invalid security test JSON","success":false}
```

409 Conflict

```json
{"error":"this security test is already registered","success":false}
```

500 Internal Server Error

```json
{"error":"internal error","success":false}
```

## POST /repository

```bash
curl -i -H "Content-Type: application/json" -d '{"repositoryURL":"https://github.com/huskyci-org/huskyCI2", "repositoryBranch":"master"}' http://localhost:8888/repository
```

201 Created

```json
{"error":"none","success":true}
```

400 Bad Request

```json
{"error":"invalid repository JSON","success":false}
```

409 Conflict

```json
{"error":"this repository is already registered","success":false}
```

500 Internal Server Error

```json
{"error":"internal error","success":false}
```

# Environment variables

This section describes each environment variable that is used by HuskyCI API. Use your own organization configuration in each of them.This section describes each environment variable that is used by HuskyCI API. Use your own organization configuration in each of them.

## Mandatory

|              Name             | Description                                | Example                                 |
|:-----------------------------:|--------------------------------------------|-----------------------------------------|
| HUSKYCI_DATABASE_DB_ADDR      | DB server address                          | 10.10.10.12                             |
| HUSKYCI_DATABASE_DB_NAME      | DB name                                    | huskyCI-DB-123                          |
| HUSKYCI_DATABASE_DB_USERNAME  | DB username                                | huskyCI-User-123                        |
| HUSKYCI_DATABASE_DB_PASSWORD  | DB password                                | 1w1lln0tU53th15p455w0rd                 |
| HUSKYCI_API_DEFAULT_USERNAME  | API Admin username                         | huskyCIAdmin                            |
| HUSKYCI_API_DEFAULT_PASSWORD  | API Admin password                         | huskyCIPassword                         |
| HUSKYCI_API_ALLOW_ORIGIN_CORS | CORS domanis                               | <https://huskyci.myorg.com>             |
| HUSKYCI_DOCKERAPI_ADDR        | Docker API host address                    | 10.10.10.13                             |
| HUSKYCI_DOCKERAPI_CERT_PATH   | Path which contains certificates generated | /go/src/github.com/huskyci-org/huskyCI/ |

## Optional

| Name                                 | Description                                                                                                                                 | Default Value                                                              |
|--------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| HUSKYCI_API_DEFAULT_HASH_FUNCTION    | Hash function used                                                                                                                          | SHA512                                                                     |
| HUSKYCI_API_DEFAULT_ITERATIONS       | PBKDF2 Number of iterations                                                                                                                 | 100000                                                                     |
| HUSKYCI_API_DEFAULT_KEY_LENGTH       | PBKDF2 Key length                                                                                                                           | 512                                                                        |
| HUSKYCI_API_PORT                     | huskyCI API port                                                                                                                            | 8888                                                                       |
| HUSKYCI_API_ALLOW_ORIGIN_CORS        | Domain to set CORS configuration                                                                                                            | localhost                                                                  |
| HUSKYCI_API_ENABLE_HTTPS             | Bool to initiate huskyCI API using TLS                                                                                                      | false                                                                      |
| HUSKYCI_API_GIT_PRIVATE_SSH_KEY      | Private SSH key used to clone authenticated git repositories                                                                                | ""                                                                         |
| HUSKYCI_API_GIT_SSH_URL              | Internal SSH URL that GoSec will use for cloning the internal repo                                                                          | ""                                                                         |
| HUSKYCI_API_GIT_URL_TO_SUBSTITUTE    | Internal repository HTTPS URL to be substituted by the SSH one                                                                              | ""                                                                         |
| HUSKYCI_LOGGING_GRAYLOG_ADDR         | Graylog server address                                                                                                                      | ""                                                                         |
| HUSKYCI_LOGGING_GRAYLOG_PROTO        | Protocol used to send events to graylog                                                                                                     | "" (use `tcp` or `udp`)                                                        |
| HUSKYCI_LOGGING_GRAYLOG_APP_NAME     | App name used for logging                                                                                                                   | ""                                                                         |
| HUSKYCI_LOGGING_GRAYLOG_TAG          | Tag to be sent on GLEF                                                                                                                      | ""                                                                         |
| HUSKYCI_LOGGING_GRAYLOG_DEV          | If set to true, log is printed to STDOUT and not sent to Graylog                                                                            | "" (use `true` or `false`)                                                     |
| HUSKYCI_DATABASE_TYPE                | Database type                                                                                                                               | mongodb (use `postgresql` or `mongodb`)                                        |
| HUSKYCI_DATABASE_DB_MAX_OPEN_CONNS   | Number of max allowed DB open connections                                                                                                   | 1                                                                          |
| HUSKYCI_DATABASE_DB_MAX_IDLE_CONNS   | Number of max allowed DB idle                                                                                                               | 1                                                                          |
| HUSKYCI_DATABASE_DB_CONN_MAXLIFETIME | Number of max duration of a DB connection                                                                                                   | time.hour (use nanoseconds)                                                |
| HUSKYCI_DATABASE_DB_PORT             | Database port                                                                                                                               | 27017                                                                      |
| HUSKYCI_DATABASE_DB_TIMEOUT          | Database timeout                                                                                                                            | 60 (use seconds)                                                           |
| HUSKYCI_DATABASE_DB_POOL_LIMIT       | Database Pool Limit                                                                                                                         | 1000                                                                       |
| HUSKYCI_DOCKERAPI_PORT               | Docker API port                                                                                                                             | 2376                                                                       |
| HUSKYCI_DOCKERAPI_TLS_VERIFY         | Boolean to verify TLS certificates at Docker API host                                                                                       | 1 (use `1`, `0` or `true`, `false`)                                                |
| HUSKYCI_DOCKERAPI_CERT_FILE_VALUE    | Content of `cert.pem` certificate. To be used if deploying in Tsuru without the need to pass `cert.pem` as part of the command.                 | "" (use `-----BEGIN CERTIFICATE----- ... -----END CERTIFICATE-----`)         |
| HUSKYCI_DOCKERAPI_CERT_KEY_VALUE     | Content of `key.pem` key. To be used if deploying in Tsuru without the need to pass `key.pem` as part of the command.                           | "" (use `-----BEGIN RSA PRIVATE KEY----- ... -----END RSA PRIVATE KEY-----`) |
| HUSKYCI_DOCKERAPI_API_TLS_CERT_VALUE | Content of `api-tls-cert.pem` certificate. To be used if deploying in Tsuru without the need to pass `api-tls-cert.pem` as part of the command. | "" (`use -----BEGIN CERTIFICATE----- ... -----END CERTIFICATE-----`)         |
| HUSKYCI_DOCKERAPI_API_TLS_KEY_VALUE  | Content of `api-tls-key.pem` key. To be used when deploying in Tsuru without the need to pass `api-tls-key.pem` as part of the command.         | "" (use `-----BEGIN PRIVATE KEY----- ... -----END PRIVATE KEY-----`)         |
| HUSKYCI_DOCKERAPI_CERT_CA_VALUE      | Content of `ca.pem` certificate. To be used when deploying in Tsuru without the need to pass `ca.pem` as part of the command.                   | "" ( use `-----BEGIN CERTIFICATE----- ... -----END CERTIFICATE-----`)        |
