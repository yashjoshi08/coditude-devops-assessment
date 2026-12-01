# Notes App on AWS EC2

This is my submission for the Coditude DevOps assessment. It deploys a small Notes application on AWS EC2 without containers: a Next.js frontend, a FastAPI backend and a PostgreSQL database on RDS. The infrastructure is written in CloudFormation, and releases go out through GitHub Actions and CodeDeploy.

![AWS EC2 Architecture](docs/architecture-diagram.png)

## How it fits together

Traffic comes in through an Application Load Balancer. Requests to `/notes` go to the FastAPI backend on port 8000, and everything else goes to the Next.js frontend on port 3000. Both run on EC2 instances in an Auto Scaling Group across two Availability Zones, and the backend talks to RDS PostgreSQL in private database subnets.

Dev and prod use the same templates. Only the parameter files differ.

## Repo layout

- `frontend/` - Next.js app
- `backend/` - FastAPI app and `requirements.txt`
- `infrastructure/cloudformation/` - six templates: network, security-groups, database, load-balancer, compute, codedeploy
- `infrastructure/environments/` - `dev.json` and `prod.json`
- `deployment/codedeploy/` - the `appspec.yml`
- `deployment/scripts/` - the infrastructure deploy script and the CodeDeploy lifecycle scripts
- `.github/workflows/` - one workflow for infrastructure, one for the application
- `docs/` - architecture diagram

## Running it locally

Backend:

```bash
cd backend
python -m venv venv
source venv/bin/activate        # on Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # fill in your local Postgres details
uvicorn main:app --port 8000
```

Frontend, in a second terminal:

```bash
cd frontend
npm ci
npm run dev
```

## Deploying the infrastructure

You need the AWS CLI configured and PowerShell.

```powershell
# validates the config and parameters only, creates nothing
./deployment/scripts/deploy-infrastructure.ps1 -Environment dev

# creates the stacks
./deployment/scripts/deploy-infrastructure.ps1 -Environment dev -ExecuteDeployment
```

I made validation the default so the script can't create AWS resources by accident. Stacks are named `<environment>-<name>` and deployed in this order: network, security-groups, database, load-balancer, compute, codedeploy.

The infrastructure workflow runs the same script. It lints the templates with cfn-lint first and only deploys when `execute_deployment` is set to true.

## Deploying the application

Infrastructure and application changes are kept separate on purpose. The application workflow doesn't touch the stacks.

A push to `main` on the app paths builds the frontend and packages a CodeDeploy ZIP. To actually release it, run the **Deploy Application** workflow manually, pick the environment and set `deploy_to_aws` to true. It uploads the package to S3 and starts a CodeDeploy deployment.

On each instance, CodeDeploy runs four steps:

1. `ApplicationStop` stops the running services
2. `AfterInstall` installs dependencies and builds the frontend
3. `ApplicationStart` reads the database secret, writes a protected env file and starts the services under systemd
4. `ValidateService` checks that both services respond

## Dev vs prod

| | dev | prod |
|---|---|---|
| EC2 | t3.micro, 1 instance (max 2) | t3.small, 2 instances (max 6) |
| RDS | db.t3.micro, single-AZ | db.t3.small, Multi-AZ |
| Deletion protection | off | on |

## Security choices

- Only the load balancer takes internet traffic. The app and database tiers are private with no public IPs.
- Security groups reference each other: the app only accepts traffic from the ALB, and the database only from the app.
- No SSH. I use Systems Manager Session Manager for instance access.
- The DB password is created and managed by RDS in Secrets Manager. The startup script reads it at runtime, so nothing sensitive is in the repo.
- EBS and RDS storage are encrypted, and instances require IMDSv2.

