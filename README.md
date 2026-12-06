# product-service: Node.js Product Microservice

A small **Node.js microservice** for products, using only the Node.js standard library (**no runtime dependencies**). It is one of three services in a microservices, Docker, Kubernetes and GitOps practice project.

**Keywords:** nodejs, microservice, rest api, docker, github actions, kubernetes, argocd, gitops

## Quick facts
| | |
|---|---|
| Port | `3002` |
| Run | `node index.js` |
| Test | `npm test` |
| Build image | `docker build -t product-service .` |
| Health | `GET /health` (includes `version`) |
| Version | `GET /version`: the git SHA baked in at build time (`--build-arg GIT_SHA=<sha>`), `dev` if not set |

## Related repositories
- [user-service](https://github.com/reynaldiekoz98/user-service), [product-service](https://github.com/reynaldiekoz98/product-service), [order-service](https://github.com/reynaldiekoz98/order-service): the three services
- [microservice-monorepo](https://github.com/reynaldiekoz98/microservice-monorepo): Kubernetes manifests and the ArgoCD Application that deploy them (GitOps)

## CI/CD
GitHub Actions (`.github/workflows/ci.yml`) builds the Docker image (the Dockerfile runs `npm test`) and scans it with Trivy. Images are published to GitHub Container Registry, tagged with the 7-character git SHA.

