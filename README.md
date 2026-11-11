# DevOps Bootcamp Final Project

A containerised web app on AWS, built end to end with infrastructure as code, configuration management, CI/CD and monitoring. The infrastructure is **ephemeral by design**: it is created with one command, torn down with another, and costs nothing while it is down.

| | |
|---|---|
| **Infrastructure** | Terraform (AWS VPC, EC2, ECR, IAM, Cloudflare DNS + Tunnel), remote state in S3 |
| **Configuration** | Ansible, run from a controller inside the VPC |
| **App** | Three.js microsite, multi-stage Docker build, nginx |
| **CI/CD** | GitHub Actions with OIDC (no stored AWS keys) |
| **Monitoring** | Prometheus + node_exporter + Grafana, provisioned from code |

![Web app on the custom domain](assets/screenshots/app-live-web-domain.png)

## Architecture

```mermaid
flowchart LR
    user([User])
    cf[Cloudflare<br/>DNS + Tunnel]
    gh[GitHub Actions]

    subgraph aws[AWS VPC 10.0.0.0/24]
        direction LR
        subgraph pub[Public subnet]
            web["web server<br/>nginx container · node_exporter"]
        end
        subgraph priv[Private subnet]
            ctrl[controller<br/>Ansible]
            mon["monitoring<br/>Prometheus · Grafana · cloudflared"]
        end
        nat[NAT gateway]
        ecr[(ECR)]
    end

    user -->|"web.domain :80"| web
    user -->|"monitoring.domain"| cf
    cf -. "outbound tunnel" .- mon
    ctrl -->|"SSH, inside VPC only"| web
    ctrl -->|"SSH, inside VPC only"| mon
    mon -->|"scrape :9100"| web
    web -->|"pull image"| ecr
    priv --> nat
    gh -->|"OIDC · push image"| ecr
    gh -->|"OIDC · SSM command"| ctrl
```

- **Web server** is the only host with a public address (Elastic IP, port 80). Port 22 is open to the VPC only, never the internet.
- **Controller and monitoring** sit in a private subnet and reach the internet through the NAT gateway. Nothing inbound is open to them.
- **Grafana is reached through a Cloudflare Tunnel.** The monitoring server dials out to Cloudflare, so no port is opened for it at all.
- **Shell access is via AWS Systems Manager**, not SSH from the internet.

## Repository layout

```
app/          Three.js app, Dockerfile, unit tests
terraform/    VPC, EC2, ECR, IAM, Cloudflare (main stack, applied/destroyed per session)
terraform/bootstrap/   GitHub OIDC provider + CI IAM roles (permanent)
ansible/      Playbooks: Docker, app deploy, node_exporter, monitoring stack, tunnel
.github/workflows/     ci.yml, plan.yml, deploy.yml
docs/         Build log, screenshots
```

## CI/CD

| Workflow | Trigger | What it does |
|---|---|---|
| [ci.yml](.github/workflows/ci.yml) | every PR, push to `main` | `terraform fmt` + `validate`, `ansible-lint`, app unit tests and build |
| [plan.yml](.github/workflows/plan.yml) | PRs touching `terraform/` | `terraform plan` with a **read-only** role, posted as a PR comment |
| [deploy.yml](.github/workflows/deploy.yml) | push to `main` touching the app | builds the image, pushes a commit-SHA tag to ECR, deploys over SSM, smoke-tests the domain |

`main` is protected by a ruleset: changes go through a PR and the three CI checks must pass.

## Screenshots

| Grafana dashboard | Prometheus targets |
|---|---|
| ![Grafana dashboard](assets/screenshots/grafana-dashboard-domain.png) | ![Prometheus targets up](assets/screenshots/prometheus-targets-up.png) |

| `terraform apply` | Ansible run |
|---|---|
| ![terraform apply output](assets/screenshots/terraform-apply-output.png) | ![ansible-playbook run](assets/screenshots/ansible-playbook-run.png) |

## Live demo

The infrastructure is not running permanently, on purpose. Leaving a NAT gateway and three servers up around the clock is a monthly bill for no benefit. The screenshots above, the CI run history in the Actions tab and the demo video (coming soon) show it working. For a live walkthrough, the whole stack comes back up in minutes:

```bash
cd terraform && terraform apply      # ~45 resources
# on the controller: install Ansible, clone the repo, run the playbooks
cd terraform && terraform destroy    # when done
```
