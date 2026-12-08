# Jhon Paulo Tenorio

Cloud and DevOps-focused IT student at De La Salle Lipa (BSIT, graduating 2027). I automate Linux server setup with cloud-init, build CI pipelines in GitHub Actions, and build and test full-stack apps in React, TypeScript and Node.js.

> [!NOTE]
> **Looking for a 486-hour OJT, available immediately.** Mon–Fri with no remaining classes; onsite, hybrid or remote. Based in Lipa, Batangas and willing to relocate to Metro Manila.

[Email](mailto:jhonpaulo.hernandez.tenorio@gmail.com) · [LinkedIn](https://www.linkedin.com/in/jhon-paulo-tenorio-82ab973b1/)

| Hiring for | Start here |
|---|---|
| Cloud / DevOps | [Automated Server Provisioning](https://github.com/papap7/devops-project): cloud-init tested on AWS EC2, GitHub Actions CI with a Trivy scan gate, 12 incident write-ups |
| Software development | [ADAS capstone](https://github.com/bayie27/adas-capstone): 61 merged pull requests on a React 19 + TypeScript frontend I also designed |
| QA / testing | 170+ frontend tests on ADAS, including tests for 13 components teammates built; 155 API tests in CI on [CloudOps Portal](https://github.com/papap7/cloudops-portal-api) |
| IT support | Linux, firewall and Docker troubleshooting in my [incident log](https://github.com/papap7/devops-project/blob/main/docs/incident-log.md); client-facing team lead at 70+ events (below) |

## Now building: [Automated Server Provisioning](https://github.com/papap7/devops-project)

✅ Server &nbsp;·&nbsp; ✅ Container &nbsp;·&nbsp; 🟡 CI (7 of 11) &nbsp;·&nbsp; ⬜ Deploy &nbsp;·&nbsp; ⬜ Terraform &nbsp;·&nbsp; ⬜ Monitoring

*Each phase has an evidence file with the commands I ran and their output.*

- **One file, zero manual steps:** `cloud-init.yaml` turns a fresh Ubuntu 24.04 machine into a Docker host with UFW and SSH key-only login. Ready in under 2 minutes on AWS EC2 (t4g.small, arm64) and on a local VM.
- **Container:** the Flask app runs in a non-root gunicorn image, and `/version` returns the commit SHA baked in at build time.
- **Pinned actions:** every action is pinned to a full commit SHA, and a repo setting refuses unpinned ones. The Trivy version is pinned separately, because pinning the action doesn't pin the scanner it downloads.
- **Incidents:** 12 written up in an [incident log](https://github.com/papap7/devops-project/blob/main/docs/incident-log.md) (symptom, root cause, fix, prevention), 6 of them deliberate failure experiments.

**CI pipeline (GitHub Actions).** Two gates stop a bad change (red outline), and a repo setting refuses any action not pinned to a commit SHA.

```mermaid
flowchart LR
    T["pytest<br/>on every PR"] -->|fails| B1["Merge blocked<br/>by branch ruleset"]
    T -->|"passes,<br/>merge to main"| D["pytest again,<br/>arm64 docker build"]
    D --> S["Trivy scan"]
    S -->|"fixable<br/>CRITICAL"| B2["Push skipped"]
    S -->|clean| G[("GHCR<br/>:commit-sha<br/>:latest")]
    G -.->|"Phase 4,<br/>not started"| V["VM pulls,<br/>health-checks,<br/>rolls back"]
    classDef stop stroke:#d1242f,stroke-width:2px
    classDef planned stroke-dasharray:5 5
    class B1,B2 stop
    class V planned
```

I made all three checks fail on purpose before trusting them: a broken test ([PR #4](https://github.com/papap7/devops-project/pull/4)), an unpinned action ([PR #11](https://github.com/papap7/devops-project/pull/11)) and an old `nginx:1.21` image with 22 fixable CRITICALs ([PR #15](https://github.com/papap7/devops-project/pull/15)).

<img src="assets/ci-scan-blocks-push.jpg" width="800" alt="GitHub Actions run for PR #15: pytest passed, the Trivy scan step failed and the Push step was skipped">

<sub>The PR #15 run: tests pass, Trivy fails the build, and the push to GHCR never happens.</sub>

**Limits I know about:** only fixable CRITICALs block the push. Trivy matches packages against known CVEs, so it can't find bugs in my own code, and an image that passes today can fail later as its database updates.

<details>
<summary><b>Three things that broke, and what I changed</b> (SSH lockout, a ruleset that protected nothing, Docker ports bypassing UFW)</summary>

<br>

1. **SSH lockout, caught before the first EC2 launch.** UFW allowed SSH only from the default gateway: my Mac on the local VM, but the VPC router on EC2. The config now checks which platform it's on, and on AWS the security group does the SSH filtering.
2. **A ruleset that protected nothing.** A PR with a failing test still showed a merge button. The ruleset's target had been saved as `refs/heads/"main"`, quotes included, so it matched no real branch. I retargeted it and confirmed a failing PR is now blocked:

   <img src="assets/ci-merge-blocked.jpg" width="560" alt="Pull request with a failing required pytest check: merging is blocked due to failing merge requirements">
3. **Docker ports bypass UFW.** A container on port 8080 was reachable from my Mac although UFW allowed only 22 and 80, because Docker's NAT rules send published-port traffic through the FORWARD chain, past UFW's incoming rules. Internal containers now bind to `127.0.0.1`.

</details>

**Next:** Phase 4, a pull-based deploy on the VM with a health check and rollback. Terraform and monitoring come after that, and neither is started.

## Other projects

**[ADAS: Accident Detection and Alert System](https://github.com/bayie27/adas-capstone)** · Capstone, 4-person team · *React 19, TypeScript, FastAPI, YOLO*<br>
Frontend developer, UI/UX designer and the team's tester on an AI accident alert system designed for Lipa City CDRRMO's 418-camera CCTV network. 61 merged pull requests, 170+ frontend tests, SUS 89.4/100 from 3 operators and an admin.

<img src="assets/adas-dashboard.jpg" width="800" alt="ADAS operator dashboard showing peak accident hours and accident frequency by camera">

<sub>The ADAS dashboard I designed in Figma and built, running on simulated camera data.</sub>

**CloudOps Portal** · class project · [live](https://cloudops-portal-tenorio.vercel.app) · [frontend](https://github.com/papap7/cloudops-portal) · [API](https://github.com/papap7/cloudops-portal-api) · *Node.js, Express, TypeScript, MongoDB*<br>
An 11-endpoint REST API with JWT login and 155 tests that GitHub Actions runs on every push. Traced a cross-domain CORS caching bug to its root cause and added a regression test.

**[Cloud Security with AWS IAM](https://nextwork.ai/grateful_blue_vibrant_surinam_cherry/docs/51a5fd24-7458-58a6-8653-9b90119a0e4a)** · NextWork, guided<br>
Tag-based IAM policy that lets an intern manage the dev EC2 instance but not production, verified with the IAM Policy Simulator.

## Toolbox

Only tools I've used in my own projects.

- **Cloud and DevOps:** AWS (EC2, IAM, security groups), cloud-init, Docker (basics), GitHub Actions CI, GHCR, branch rulesets, Trivy, Vercel
- **Systems:** Linux (Ubuntu), Bash, systemd, SSH, UFW
- **Languages:** Python, TypeScript, JavaScript, SQL
- **Frameworks and data:** Flask, FastAPI, Node.js, Express, React, MongoDB, Supabase
- **Testing and tools:** pytest, Vitest, React Testing Library, Supertest · Git, GitHub pull requests, Figma

## How I work

- When something breaks, I write it up: symptom, root cause, fix, prevention.
- I make a safety check fail on purpose before I trust it.
- I use Claude Code as a mentor, pair programmer and reviewer, and I'm happy to walk through any of my code in an interview.

Outside tech, I'm a freelance head bartender: I lead teams of up to 7 staff at private and corporate events (70+ so far, 50 to 800 guests), and I'm the client's main point of contact on site, with 20+ repeat clients.

<sub>Last updated December 2026</sub>
