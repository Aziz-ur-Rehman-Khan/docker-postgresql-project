# OMS API: containerised and deployed to Kubernetes

An order management REST API (Ruby on Rails 6, PostgreSQL) that I took as an existing, working application and made deployable: containerised it, added CI, and wrote Kubernetes manifests and a Helm chart for it.

> The Rails application itself was written by its original authors (see the commit history). My work is the DevOps layer described below.

## What I added

| Area | Files | What it does |
|------|-------|--------------|
| Container image | `Dockerfile` | Ruby 2.7 image with gems installed at build time; starts the Rails server |
| Local stack | `docker-compose.yml` | API plus PostgreSQL 14 with a health check, so the API starts only once the database accepts connections; `db:prepare` creates and migrates the database |
| CI | `.github/workflows/rubyonrails.yml` | Runs the RSpec suite against a PostgreSQL service container on every push and pull request |
| Kubernetes | `deployment.yaml`, `service.yaml`, `pv.yaml` | Deployment, NodePort service and a persistent volume for PostgreSQL |
| Helm | `oms-api-helmchart/` | Chart for the API with the Bitnami PostgreSQL chart as a dependency |

## Run it with Docker

```bash
docker compose up --build
curl localhost:3000/api/v1/products
```

## Deploy with Helm

```bash
helm dependency build oms-api-helmchart
helm install oms-api oms-api-helmchart
```

---

## Original application README

## OMS API

### Development Setup
- Ruby version 2.7.1
- Rails version 6.0.4
### System Level Dependencies:
- PostgreSQL 14.1
### Project Level Dependencies
- bundle install
### Setting up the Database
```
rails db:create
```
```
rails db:migrate
```
```
rails db:seed
```
### Start the Rails Server
```
rails server
```
### Running Tests
```
bundle exec rspec
```
