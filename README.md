cat << 'EOF' > README.md
# Ansible Kubernetes AWS Deployment

This repository contains Ansible playbooks, inventory, and Kubernetes manifests (`deployment.yml` and `service.yml`) for deploying workloads on AWS.

## Project Structure
- `inventory/hosts`: Target host inventory
- `playbooks/`: `setup.yml`, `docker.yml`, and `deploy.yml`
- `files/`: Kubernetes deployment and service manifests
EOF

git add README.md
git commit -m "Add README.md"
git push origin main
