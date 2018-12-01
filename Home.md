# 下準備

事前にテスト用のGitHubアカウント・DockerHubアカウントを作成し、Organizationを作成してください。

Organization名: amsy810org

* GitHub
  * https://github.com/account/organizations/new
* DockerHub
  * https://hub.docker.com/organizations/add/

## GitHub

### Organizationの作成とFork

* https://github.com/settings/tokens
  * repoに対しての権限を付与

```
curl -H "Authorization: token $GITHUB_TOKEN" -X POST https://api.github.com/repos/containerdaysjp/showks-canvas/forks -d "{\"organization\": \"$ORGANIZATION\"}"
curl -H "Authorization: token $GITHUB_TOKEN" -X POST https://api.github.com/repos/containerdaysjp/showks-aggregator/forks -d "{\"organization\": \"$ORGANIZATION\"}"
curl -H "Authorization: token $GITHUB_TOKEN" -X POST https://api.github.com/repos/containerdaysjp/showks-portal-frontend/forks -d "{\"organization\": \"$ORGANIZATION\"}"
curl -H "Authorization: token $GITHUB_TOKEN" -X POST https://api.github.com/repos/containerdaysjp/showks-concourse-pipelines/forks -d "{\"organization\": \"$ORGANIZATION\"}"
curl -H "Authorization: token $GITHUB_TOKEN" -X POST https://api.github.com/repos/containerdaysjp/showks-spinnaker-pipelines/forks -d "{\"organization\": \"$ORGANIZATION\"}"
curl -H "Authorization: token $GITHUB_TOKEN" -X POST https://api.github.com/repos/containerdaysjp/showks-form/forks -d "{\"organization\": \"$ORGANIZATION\"}"
curl -H "Authorization: token $GITHUB_TOKEN" -X POST https://api.github.com/repos/containerdaysjp/showks-terraform/forks -d "{\"organization\": \"$ORGANIZATION\"}"
curl -H "Authorization: token $GITHUB_TOKEN" -X POST https://api.github.com/repos/containerdaysjp/showks-manifests-stg/forks -d "{\"organization\": \"$ORGANIZATION\"}"
curl -H "Authorization: token $GITHUB_TOKEN" -X POST https://api.github.com/repos/containerdaysjp/showks-manifests-prod/forks -d "{\"organization\": \"$ORGANIZATION\"}"
```


## Google Cloud Registry

```
gcloud create...
showks-aggregator
showks-portal-frontend
showks-form

```


# Terraform

# Cluster Services

# Concourse Pipeline

# Spinnaker Pipeline
