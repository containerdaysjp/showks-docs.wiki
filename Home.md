# 下準備

事前にテスト用のGitHubアカウント・DockerHubアカウントを作成し、Organizationを作成してください。

Organization名: amsy810org

* GitHub
  * https://github.com/account/organizations/new
* DockerHub
  * https://hub.docker.com/organizations/add/

## GitHub

### Organizationの作成とFork

https://github.com/settings/tokens

```
ORGANIZATION=amsy810org
OAUTH_TOKEN=XXXXXXXXXXXXX

curl -H "Authorization: token OAUTH_TOKEN" -X POST https://api.github.com/repos/containerdaysjp/showks-canvas/forks -d "{'organization': '$ORGANIZATION'}"
```

## DockerHub

# Terraform

# Cluster Services

# Concourse Pipeline

# Spinnaker Pipeline
