# Hi, I'm Jhon Paulo Tenorio

Aspiring **Cloud & DevOps Engineer** and 4th-year IT student at De La Salle Lipa, looking for a cloud engineering, DevOps or software engineering internship (OJT) from December 2026. I build and deploy full-stack apps, and I'm learning to automate how infrastructure is set up, shipped and monitored, starting on AWS.

[LinkedIn](https://www.linkedin.com/in/jhon-paulo-tenorio-82ab973b1/) · jhonpaulo.hernandez.tenorio@gmail.com

## What I'm working on

**[DevOps project](https://github.com/papap7/devops-project)** (in progress)

- **Done:** one cloud-init file builds a hardened Ubuntu 24.04 server (Docker, UFW, SSH key-only login) with zero manual steps, verified on **AWS EC2** (Graviton, Singapore region) and on a local VM.
- **Caught before launch:** an SSH lockout on EC2. My UFW rule trusted the default gateway, which on EC2 is the VPC router, so the file now checks the platform and leaves source filtering to the security group.
- **Logged:** 6 incidents, each with root cause and prevention, in an [incident log](https://github.com/papap7/devops-project/blob/main/docs/incident-log.md).
- **Next:** a Dockerfile for the Flask app, then GitHub Actions CI that builds the image and pushes it to GHCR. Later: automated deployment, Terraform and monitoring.

## Projects

- **[ADAS: Accident Detection and Alert System](https://github.com/bayie27/adas-capstone)** (capstone, 4-person team) — AI accident alerts for Lipa City CDRRMO's 418-camera CCTV network (Python, FastAPI, YOLO, React, TypeScript). I merged 61 PRs on the operator dashboard, wrote 170+ tests, and fixed the bugs found when 3 operators and an admin tested it.
- **[CloudOps Portal: Frontend](https://github.com/papap7/cloudops-portal)** — React 19, TypeScript, Tailwind, TanStack Query, deployed on Vercel ([live](https://cloudops-portal-tenorio.vercel.app))
- **[CloudOps Portal: API](https://github.com/papap7/itelect4-backend)** — Node.js, Express, TypeScript, MongoDB, JWT auth, 155 tests in CI, deployed on Vercel ([live](https://itelect4-backend-sand.vercel.app))
- **AWS IAM lab** (guided, NextWork) — secured a new AWS account (MFA, locked-down root, Free Tier alerts) and wrote a tag-based IAM policy that lets an intern manage dev EC2 but not production
- **[Express Local Marketplace API](https://github.com/papap7/express-local-marketplace)** — REST API with JWT auth, role-based access and security middleware

## Skills

**Comfortable with:** AWS (EC2, IAM, security groups), Linux (Ubuntu), Bash, cloud-init, Docker, Git and GitHub, GitHub Actions CI, Python, TypeScript and JavaScript, React, Node.js and Express, MongoDB, REST APIs, Vitest, Vercel deployment, C++

**Learning now:** container images and registries, CI/CD pipelines, Terraform, Prometheus and Grafana
