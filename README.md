# BookMyShow Clone: DevSecOps Pipeline to Docker and Amazon EKS

A React movie and event ticketing interface (a BookMyShow-style clone) with two Jenkins pipelines: one that scans, builds and runs it as a Docker container, and one that deploys it to Amazon EKS.

> Educational project. Not affiliated with or endorsed by BookMyShow.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Amazon EKS](https://img.shields.io/badge/Amazon_EKS-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)

<p>
  <img alt="Last commit" src="https://img.shields.io/github/last-commit/RajGenStack/Deployment-of-Online-Ticketing-and-Event-Management-Application?style=flat-square&labelColor=0d1117&color=ff6b35">
  <img alt="Top language" src="https://img.shields.io/github/languages/top/RajGenStack/Deployment-of-Online-Ticketing-and-Event-Management-Application?style=flat-square&labelColor=0d1117&color=8b949e">
  <img alt="Repository size" src="https://img.shields.io/github/repo-size/RajGenStack/Deployment-of-Online-Ticketing-and-Event-Management-Application?style=flat-square&labelColor=0d1117&color=8b949e">
</p>

## What this demonstrates

- One codebase with two delivery targets: a container on a host, and a managed Kubernetes cluster
- Running quality and security gates before an image is ever published
- Exposing a deployment publicly through a Kubernetes LoadBalancer service

## The application

`bookmyshow-app/` is a React app with movie and event carousels on the home page, a movie details page, cinema and showtime selection, seat selection, food add-ons, an order summary, payment screens and booking history.

## Pipelines

| File | Final stage |
|---|---|
| `Jenkinsfile1` | Runs the image as a container on port 3000 |
| `Jenkinsfile2` | Deploys to the EKS cluster `capstone-bms` in `us-east-1` with `kubectl`, then emails the build log |

Both share the same build and security stages:

```mermaid
flowchart LR
    A["Clean workspace"] --> B["Git checkout"]
    B --> C["SonarQube analysis"]
    C --> D["Quality gate"]
    D --> E["npm install"]
    E --> F["OWASP Dependency-Check"]
    F --> G["Trivy filesystem scan"]
    G --> H["Docker build + push<br/>bms:latest"]
    H --> I1["Jenkinsfile1:<br/>docker run on :3000"]
    H --> I2["Jenkinsfile2:<br/>kubectl apply to EKS"]
```

Each file starts with a one-line label, `(without K8S Stage)` or `(with K8S Stage)`. Remove that line before pasting the pipeline into a Jenkins job.

### Jenkins setup

- Tools: JDK `jdk17`, Node.js `node23`, SonarQube Scanner `sonar-scanner`, Dependency-Check `DP-Check`
- SonarQube server: `sonar-server`
- Credentials: `Sonar-token` and `docker` (Docker Hub)
- For `Jenkinsfile2`: the AWS CLI and `kubectl` on the agent, with AWS credentials that can access the cluster

`Jenkinsfile1` clones the upstream course repository and `Jenkinsfile2` clones a personal copy. Point both at your own repository and Docker Hub namespace.

## Kubernetes

| Manifest | Creates |
|---|---|
| `deployment.yml` | Deployment: 2 replicas of `captainnoor1/bms:latest` on port 3000 |
| `service.yml` | `LoadBalancer` Service: port 80 → 3000 |

```bash
aws eks update-kubeconfig --name capstone-bms --region us-east-1
kubectl apply -f deployment.yml -f service.yml
kubectl get svc bms-service    # EXTERNAL-IP is the load balancer address
```

## Run with Docker

```bash
cd bookmyshow-app
docker build -t bms .
docker run -p 3000:3000 bms
```

Open http://localhost:3000.

## Credits

Based on [KastroVKiran/Book-My-Show](https://github.com/KastroVKiran/Book-My-Show) from Learn With Kastro.

---

<div align="center">
  <sub>Maintained by <a href="https://github.com/RajGenStack">Rajan Kumar</a> · <a href="https://www.linkedin.com/in/rajan-kumar42">LinkedIn</a></sub>
</div>
