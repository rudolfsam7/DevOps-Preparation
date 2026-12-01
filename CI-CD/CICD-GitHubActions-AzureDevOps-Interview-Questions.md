# CI/CD Interview Questions & Answers: GitHub Actions and Azure DevOps (Easy → Medium → Hard)

A study guide for DevOps / Cloud / Platform engineer interviews.
Covers how CI/CD works, GitHub Actions, Azure DevOps Pipelines, deployments, security, error handling and troubleshooting.
Answers are written in simple language with YAML examples you can practice.

## Table of Contents

1. [CI/CD and Git Fundamentals](#1-cicd-and-git-fundamentals)
2. [GitHub Actions: How It Works](#2-github-actions-how-it-works)
3. [GitHub Actions: Secrets, OIDC and Environments](#3-github-actions-secrets-oidc-and-environments)
4. [GitHub Actions: Advanced (Reusable Workflows, Matrix, Cache, Runners)](#4-github-actions-advanced)
5. [GitHub Actions: Troubleshooting and Error Handling](#5-github-actions-troubleshooting-and-error-handling)
6. [Azure DevOps Pipelines: How It Works](#6-azure-devops-pipelines-how-it-works)
7. [Azure DevOps: Variables, Templates and Service Connections](#7-azure-devops-variables-templates-and-service-connections)
8. [Azure DevOps: Environments, Approvals and Agents](#8-azure-devops-environments-approvals-and-agents)
9. [Azure DevOps: Troubleshooting and Error Handling](#9-azure-devops-troubleshooting-and-error-handling)
10. [Deployment Strategies and Release Management](#10-deployment-strategies-and-release-management)
11. [Docker, ACR and AKS in Pipelines](#11-docker-acr-and-aks-in-pipelines)
12. [Terraform / IaC in Pipelines](#12-terraform--iac-in-pipelines)
13. [Pipeline Security (DevSecOps)](#13-pipeline-security-devsecops)
14. [GitHub Actions vs Azure DevOps](#14-github-actions-vs-azure-devops)
15. [Scenario Questions](#15-scenario-questions)
16. [Quick Cheat Sheet](#16-quick-cheat-sheet)

> Tip: For every pipeline answer use this flow: **Trigger → Build → Test → Scan → Package → Deploy → Verify → Rollback.** Then add one real example from your own project.

---

# 1. CI/CD and Git Fundamentals

## 🟢 Easy

### Q1. What is CI, CD (Delivery) and CD (Deployment)?
| Term | Meaning | Human approval? |
|---|---|---|
| **Continuous Integration (CI)** | Developers merge code often; each merge **builds and tests automatically** | No |
| **Continuous Delivery** | Every change is **ready to release**; production deploy is a manual click | Yes |
| **Continuous Deployment** | Every change that passes tests goes to production **automatically** | No |

### Q2. Why do we use CI/CD?
Faster releases, fewer manual errors, early bug detection, consistent environments, easy rollback, and audit trail of who deployed what.

### Q3. What are the typical stages of a pipeline?
```
Code push → Checkout → Build → Unit tests → Code quality / SAST scan → Package (artifact/image)
→ Publish → Deploy Dev → Integration tests → Deploy Staging → Approval → Deploy Prod → Smoke test → Monitor
```

### Q4. What is an artifact?
The output of a build (jar, zip, Docker image, Helm chart, Terraform plan). It's built **once** and the **same artifact** is promoted through all environments (build once, deploy many).

### Q5. What is Infrastructure as Code (IaC)?
Managing infrastructure (VMs, networks, AKS) using code (Terraform, Bicep, ARM) stored in Git, so it's versioned, reviewed and repeatable.

## 🟡 Medium

### Q6. Branching strategies: GitFlow vs Trunk-based?
| | GitFlow | Trunk-based |
|---|---|---|
| Branches | main, develop, feature, release, hotfix | main + very short-lived feature branches |
| Release | Planned release branches | Continuous, often with feature flags |
| Best for | Versioned products | Fast CI/CD, SaaS, microservices |
| Merge pain | Higher | Lower |
Modern DevOps teams prefer **trunk-based** or GitHub Flow.

### Q7. `git merge` vs `git rebase`?
- **Merge**: joins two branches with a merge commit; keeps full history.
- **Rebase**: replays your commits on top of the target; **linear history**, rewrites commits. Never rebase shared/public branches.
- **Squash merge**: all PR commits become one clean commit on main.

### Q8. `git revert` vs `git reset`?
- `revert`: creates a **new commit** that undoes a previous one (safe for shared branches).
- `reset`: moves the branch pointer back (rewrites history; use only locally). `--hard` discards changes.

### Q9. What are branch protection rules / branch policies?
Rules on `main`: require PR, minimum reviewers, passing status checks (CI build), no force-push, resolve comments, linked work items, code owners review. GitHub: *branch protection / rulesets*. Azure DevOps: *branch policies*.

### Q10. What is a webhook?
An HTTP callback sent when an event happens (push, PR). CI systems use webhooks to start pipelines.

## 🔴 Hard

### Q11. How do you resolve merge conflicts and prevent them?
Resolve: `git fetch && git rebase origin/main` (or merge), edit conflict markers, `git add`, `git rebase --continue`. Prevent: small PRs, frequent merges, trunk-based development, clear code ownership, feature flags.

### Q12. What is a monorepo and how do pipelines handle it?
One repo with many services. Use **path filters** so only changed services build:
```yaml
# GitHub Actions
on:
  push:
    paths: ['services/orders/**']
# Azure DevOps
trigger:
  paths:
    include: [services/orders/*]
```
Also use build caching and reusable templates.

### Q13. How do you handle database changes in CI/CD?
Version-controlled migrations (Flyway, Liquibase, EF migrations), run in the pipeline before app deployment, make changes **backward compatible** (expand → migrate → contract), take backups, and have a tested rollback/roll-forward plan.

---

# 2. GitHub Actions: How It Works

## 🟢 Easy

### Q1. What is GitHub Actions?
GitHub's built-in CI/CD and automation platform. Workflows are YAML files in `.github/workflows/` that run when events happen in your repo.

### Q2. Explain the main components.
```
Workflow (.yml file)
 └── Event/Trigger (on:)
 └── Jobs (run in parallel by default)
      └── Runner (runs-on: ubuntu-latest)
      └── Steps (sequential)
           └── Action (uses:)  or  Shell command (run:)
```
| Term | Meaning |
|---|---|
| Workflow | Automated process defined in YAML |
| Event | Trigger (push, pull_request, schedule…) |
| Job | Set of steps on one runner |
| Step | Single task: action or command |
| Action | Reusable unit (`actions/checkout@v4`) |
| Runner | VM/container machine that executes the job |

### Q3. Write a basic CI workflow.
```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm test
      - run: npm run build
```

### Q4. Common triggers?
| Trigger | When |
|---|---|
| `push` | Code pushed |
| `pull_request` | PR opened/updated |
| `workflow_dispatch` | Manual run (with inputs) |
| `schedule` | Cron (UTC) |
| `workflow_call` | Called by another workflow (reusable) |
| `release` | Release published |
| `repository_dispatch` | External API call |
| `workflow_run` | After another workflow finishes |

### Q5. Hosted vs self-hosted runners?
| | GitHub-hosted | Self-hosted |
|---|---|---|
| Managed by | GitHub (fresh VM each job) | You |
| Network | Public internet | Can reach your private network |
| Cost | Free minutes + per-minute | Your infra cost |
| Use when | Standard builds | Private resources, special hardware, compliance |

## 🟡 Medium

### Q6. How do jobs depend on each other and share data?
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.ver.outputs.version }}
    steps:
      - id: ver
        run: echo "version=1.2.${{ github.run_number }}" >> $GITHUB_OUTPUT
  deploy:
    needs: build                         # runs after build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying ${{ needs.build.outputs.version }}"
```
Jobs run on **different machines**, so share files through **artifacts** and small values through **outputs**.

### Q7. How do you share files between jobs?
```yaml
- uses: actions/upload-artifact@v4
  with: { name: app, path: dist/ }
# in next job
- uses: actions/download-artifact@v4
  with: { name: app }
```

### Q8. Explain contexts and expressions.
`${{ github.sha }}`, `${{ github.ref_name }}`, `${{ github.actor }}`, `${{ secrets.MY_SECRET }}`, `${{ vars.ENV_NAME }}`, `${{ env.X }}`, `${{ needs.job.outputs.x }}`, `${{ runner.os }}`.
Conditions: `if: github.ref == 'refs/heads/main' && github.event_name == 'push'`.

### Q9. Status check functions in `if:`?
`success()` (default), `failure()`, `always()`, `cancelled()`.
```yaml
- name: Notify on failure
  if: failure()
  run: ./notify.sh
- name: Cleanup
  if: always()
  run: ./cleanup.sh
```

### Q10. Set environment variables.
- Workflow/job/step level `env:`.
- Between steps: `echo "NAME=value" >> $GITHUB_ENV`.
- Outputs: `echo "key=value" >> $GITHUB_OUTPUT` (the old `::set-output` is deprecated).

### Q11. How do you pass inputs to a manual workflow?
```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [dev, staging, prod]
        required: true
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to ${{ inputs.environment }}"
```

## 🔴 Hard

### Q12. What is `GITHUB_TOKEN` and why set `permissions`?
An automatic, short-lived token created per run for the repo. Its default permissions depend on org/repo settings. **Best practice**: restrict at workflow top and grant only what is needed.
```yaml
permissions:
  contents: read
  id-token: write       # for OIDC login to Azure
  pull-requests: write  # to comment on PRs
```

### Q13. Why doesn't my workflow trigger when another workflow pushes code or creates a release?
Events created using `GITHUB_TOKEN` **do not trigger new workflow runs** (prevents infinite loops), except `workflow_dispatch` and `repository_dispatch`. Use a **GitHub App token** or **PAT** if you need chaining, or use `workflow_run` / `workflow_call`.

### Q14. How are matrix builds and concurrency used?
```yaml
strategy:
  fail-fast: false
  matrix:
    os: [ubuntu-latest, windows-latest]
    node: [18, 20]
concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: true      # cancel older runs for same branch
```
Matrix creates one job per combination. Concurrency avoids two deployments racing each other (for prod, use `cancel-in-progress: false`).

### Q15. How do you limit workflow time and retries?
`timeout-minutes: 15` on jobs/steps. There is no built-in step retry; use retry actions (`nick-fields/retry`) or script loops. Use `continue-on-error: true` for non-critical steps.

---

# 3. GitHub Actions: Secrets, OIDC and Environments

## 🟢 Easy

### Q1. How do you store secrets?
Settings → Secrets and variables → Actions. Levels: **repository, environment, organization**. Use `${{ secrets.NAME }}`. Secrets are masked (`***`) in logs. Non-sensitive config goes in **variables** (`vars.NAME`).

### Q2. Do secrets work in pull requests from forks?
**No.** Fork PRs run with read-only token and no secrets for security. Use `pull_request_target` only with great care (see Hard section).

### Q3. What are GitHub Environments?
Named deployment targets (dev, staging, prod) with their own secrets/variables and **protection rules**: required reviewers, wait timer, restricted branches.
```yaml
jobs:
  deploy-prod:
    environment: production
    runs-on: ubuntu-latest
```

## 🟡 Medium

### Q4. How do you log in to Azure from GitHub Actions securely?
Use **OIDC (Workload Identity Federation)**: no client secret stored.
```yaml
permissions:
  id-token: write
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - run: az group list -o table
```
Setup: create Entra app registration/managed identity → add **federated credential** (issuer `https://token.actions.githubusercontent.com`, subject like `repo:org/repo:environment:prod`) → assign RBAC role at the required scope.

### Q5. How does OIDC work step by step?
1. Job requests an **OIDC token** from GitHub (needs `id-token: write`).
2. Token contains claims: repo, branch/environment, workflow.
3. `azure/login` sends it to Entra ID.
4. Entra checks the **federated credential** (issuer + subject + audience) matches.
5. Entra returns a short-lived access token. Nothing long-lived is stored.

### Q6. Common federated credential subject formats?
| Scenario | Subject |
|---|---|
| Branch | `repo:ORG/REPO:ref:refs/heads/main` |
| Environment | `repo:ORG/REPO:environment:prod` |
| Pull request | `repo:ORG/REPO:pull_request` |
| Tag | `repo:ORG/REPO:ref:refs/tags/v1.0` |
The subject must match **exactly**; if the job uses `environment:`, the subject becomes the environment form, not the branch form.

### Q7. Secrets vs Variables vs Environment secrets?
- **Secret**: encrypted, masked, never visible after saving.
- **Variable**: plain config (region name, app name).
- **Environment secret**: only available to jobs referencing that environment (and passing its approval rules). Best for prod credentials.

## 🔴 Hard

### Q8. Why is `pull_request_target` dangerous?
It runs in the context of the **base repo with secrets and write token**, even for fork PRs. If you check out and run the PR's code, an attacker can steal secrets. Never run untrusted PR code with `pull_request_target`; separate "build untrusted code" (`pull_request`, no secrets) from "privileged steps" (`workflow_run`).

### Q9. How do you prevent script injection in workflows?
Never insert untrusted input (PR title, branch name, issue body) directly into `run:`.
```yaml
# BAD
- run: echo "${{ github.event.pull_request.title }}"
# GOOD - pass through env var
- env:
    TITLE: ${{ github.event.pull_request.title }}
  run: echo "$TITLE"
```

### Q10. How do you secure third-party actions?
Pin to a **full commit SHA** (not a mutable tag), review source, prefer verified creators, use **Dependabot** for action updates, allow-list actions in org policy, and restrict `permissions`.
```yaml
- uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11   # v4.1.1
```

### Q11. Deployment to prod only from `main` with approvals. How?
Create environment `production` → add **required reviewers** → **deployment branches: main only** → store prod OIDC identity in environment, and federated subject `...:environment:production`. Also use branch protection on `main`.

---

# 4. GitHub Actions: Advanced

## 🟡 Medium

### Q1. How does caching work?
```yaml
- uses: actions/cache@v4
  with:
    path: ~/.m2/repository
    key: maven-${{ hashFiles('**/pom.xml') }}
    restore-keys: maven-
```
Cache is restored if `key` matches (or the closest `restore-keys` prefix). Key should change when dependencies change. Many `setup-*` actions have built-in `cache:`.

### Q2. Cache vs Artifact?
| | Cache | Artifact |
|---|---|---|
| Purpose | Speed up builds (dependencies) | Share outputs/results |
| Scope | Across runs | Within a run (also downloadable) |
| Retention | Evicted after 7 days unused / size limits | Default 90 days (configurable) |

### Q3. What are reusable workflows?
A workflow that other workflows call with `workflow_call`, to avoid copy-paste.
```yaml
# .github/workflows/deploy.yml  (the reusable one)
on:
  workflow_call:
    inputs:
      environment: { type: string, required: true }
    secrets:
      AZURE_CLIENT_ID: { required: true }
# caller
jobs:
  prod:
    uses: org/shared-workflows/.github/workflows/deploy.yml@v1
    with: { environment: prod }
    secrets: inherit
```

### Q4. Reusable workflow vs Composite action?
- **Reusable workflow**: whole **jobs** (own runner, can use environments, secrets).
- **Composite action**: a bundle of **steps** inside a job (`action.yml` with `runs: using: composite`). Good for small repeated step groups.

### Q5. How do you run jobs only when specific files changed?
`on.push.paths`/`paths-ignore`, or `dorny/paths-filter` action for job-level conditions inside one workflow.

## 🔴 Hard

### Q6. How do you set up self-hosted runners at scale?
- VMs/VMSS with the runner agent (register with token; use labels like `self-hosted, linux, prod-net`).
- Or **Actions Runner Controller (ARC)** on Kubernetes: ephemeral runner pods that autoscale per job.
- Use **ephemeral** runners (one job then destroyed) for security, runner groups and org policy to restrict which repos can use them, keep runners patched, never use self-hosted runners on **public repos** with fork PRs.

### Q7. Deploy to a private AKS/VNet from GitHub Actions?
GitHub-hosted runners can't reach private endpoints. Options: **self-hosted runners inside the VNet** (VM, VMSS or ARC), or **GitHub-hosted runners with Azure VNet integration** (private networking for GitHub-hosted runners), or `az aks command invoke` (uses control plane).

### Q8. How do you create a full CI → CD pipeline with environment promotion?
```yaml
name: ci-cd
on: { push: { branches: [main] } }
permissions: { id-token: write, contents: read }

jobs:
  build:
    runs-on: ubuntu-latest
    outputs: { tag: ${{ steps.meta.outputs.tag }} }
    steps:
      - uses: actions/checkout@v4
      - id: meta
        run: echo "tag=${GITHUB_SHA::7}" >> $GITHUB_OUTPUT
      - uses: azure/login@v2
        with: { client-id: ${{ secrets.AZ_CLIENT_ID }}, tenant-id: ${{ secrets.AZ_TENANT_ID }}, subscription-id: ${{ secrets.AZ_SUB_ID }} }
      - run: |
          az acr login -n myacr
          docker build -t myacr.azurecr.io/app:${{ steps.meta.outputs.tag }} .
          docker push myacr.azurecr.io/app:${{ steps.meta.outputs.tag }}

  deploy-dev:
    needs: build
    runs-on: ubuntu-latest
    environment: dev
    steps:
      - run: echo "deploy ${{ needs.build.outputs.tag }} to dev"

  deploy-prod:
    needs: deploy-dev
    runs-on: ubuntu-latest
    environment: production      # requires approval
    steps:
      - run: echo "deploy ${{ needs.build.outputs.tag }} to prod"
```

### Q9. How do you control costs and run time of Actions?
Cache dependencies, use path filters, cancel redundant runs (`concurrency`), set `timeout-minutes`, use smaller runners, run heavy jobs only on `main`/nightly, clean old artifacts (retention), use self-hosted runners for heavy workloads.

---

# 5. GitHub Actions: Troubleshooting and Error Handling

## 🟢 Easy

### Q1. How do you debug a failed workflow?
1. Open the run → failed job → **expand the failed step** and read the error line (not just the last line).
2. Re-run with **"Re-run jobs → Enable debug logging"**.
3. Set secrets/variables `ACTIONS_STEP_DEBUG=true` and `ACTIONS_RUNNER_DEBUG=true` for verbose logs.
4. Reproduce locally (same commands, or `act` tool).
5. Add temporary debug steps: `env`, `pwd`, `ls -la`, `${{ toJSON(github) }}` (never print secrets).

### Q2. "Process completed with exit code 1" – what does it mean?
A command inside `run:` returned non-zero. Actions runs bash with `-e` (stop on error). Look **above** the message for the real error from your tool (test failure, missing file, bad command).

### Q3. Workflow doesn't start at all. Why?
- YAML not in `.github/workflows/` or wrong extension.
- Trigger doesn't match (branch filter, path filter, event type).
- Workflow file on a non-default branch (for `schedule`/`workflow_dispatch` it must be on the **default branch**).
- Actions disabled for repo/org, or commit message has `[skip ci]`.
- YAML syntax error (check "Invalid workflow file" in the Actions tab).

## 🟡 Medium

### Q4. Error: "Resource not accessible by integration". Fix?
`GITHUB_TOKEN` lacks permission. Add the needed permission, e.g. `permissions: pull-requests: write` or `contents: write`. Also check org/repo default permissions (Settings → Actions → General → Workflow permissions). Fork PRs always get read-only.

### Q5. Job stuck: "Waiting for a runner to pick up this job".
- `runs-on` labels don't match any runner.
- Self-hosted runner is **offline** or busy (check Settings → Actions → Runners).
- Org runner group doesn't allow that repo.
- Concurrency/queue limits reached.

### Q6. `azure/login` fails with `AADSTS70021: No matching federated identity record found`.
The OIDC token claims don't match the federated credential. Check: **subject** (branch vs environment vs PR), repo name/org spelling, issuer URL, audience `api://AzureADTokenExchange`. Remember: using `environment:` changes the subject. Also confirm `permissions: id-token: write` is set.

### Q7. `azure/login` works but `az` commands give `AuthorizationFailed`.
Login is fine, **RBAC is missing**. Assign the identity the right role at the correct scope (`az role assignment create --assignee <client-id> --role Contributor --scope <rg-id>`), wait a few minutes, check resource provider registration and Azure Policy denials.

### Q8. A step passes locally but fails in Actions. Common reasons?
Different OS/tool versions, missing env vars/secrets, case-sensitive paths on Linux, line endings (CRLF), missing `fetch-depth`, relying on local cache/files, timezone, network/firewall differences, and Docker/service containers not started.

### Q9. The secret value is empty.
Name typo (case-sensitive), secret is in an **environment** but the job doesn't reference that environment, secret defined in wrong repo/org scope, it's a fork PR, or reusable workflow not passed the secret (`secrets: inherit`).

## 🔴 Hard

### Q10. How do you handle errors and retries gracefully in a workflow?
```yaml
steps:
  - name: Flaky integration test
    uses: nick-fields/retry@v3
    with:
      timeout_minutes: 10
      max_attempts: 3
      command: npm run test:integration

  - name: Optional lint
    continue-on-error: true
    run: npm run lint

  - name: Collect logs on failure
    if: failure()
    run: kubectl logs -l app=myapp --tail=200

  - name: Always clean up
    if: always()
    run: ./cleanup.sh
```
Also: `set -euo pipefail` in scripts, `timeout-minutes`, meaningful exit codes, and notifications (Slack/Teams) on failure.

### Q11. Pipeline fails with `git` errors: "shallow update not allowed" or can't see tags/history.
`actions/checkout` fetches only 1 commit by default. Use `fetch-depth: 0` for full history (needed for versioning, changelogs, SonarQube blame, `git describe`).

### Q12. Rate limiting / "API rate limit exceeded" / Docker Hub pull limit.
Authenticate requests (`GITHUB_TOKEN`), cache, use a registry mirror or **ACR/GHCR** images, login to Docker Hub with credentials, reduce parallel jobs.

### Q13. Deploy job ran twice at the same time and corrupted a deployment.
Add `concurrency` with a fixed group per environment (`group: deploy-prod`, `cancel-in-progress: false`) so deployments queue instead of overlapping. Use Terraform state locking for IaC.

### Q14. Workflow is slow. How do you optimize?
Cache dependencies/Docker layers (`cache-from: type=gha`), split independent jobs to run in parallel, use matrix sharding for tests, path filters, shallow clones, avoid reinstalling tools, use larger runners only where needed, skip docs-only changes.

---

# 6. Azure DevOps Pipelines: How It Works

## 🟢 Easy

### Q1. What is Azure DevOps?
A suite of services: **Boards** (work items), **Repos** (Git), **Pipelines** (CI/CD), **Test Plans**, **Artifacts** (package feeds).

### Q2. YAML pipeline structure?
```
Pipeline
 └── Trigger / PR trigger
 └── Variables / Parameters / Resources
 └── Stages
      └── Jobs (run on an agent from a pool)
           └── Steps (task / script / checkout)
```

### Q3. Write a basic CI pipeline.
```yaml
trigger:
  branches:
    include: [main]

pool:
  vmImage: ubuntu-latest

steps:
  - checkout: self
  - task: NodeTool@0
    inputs: { versionSpec: '20.x' }
  - script: npm ci && npm test && npm run build
    displayName: Build and test
  - publish: $(Build.ArtifactStagingDirectory)
    artifact: drop
```

### Q4. Multi-stage pipeline example.
```yaml
trigger: [main]
stages:
  - stage: Build
    jobs:
      - job: build
        pool: { vmImage: ubuntu-latest }
        steps:
          - script: echo "build"
          - publish: $(System.DefaultWorkingDirectory)
            artifact: drop
  - stage: DeployDev
    dependsOn: Build
    jobs:
      - deployment: deploy
        environment: dev
        pool: { vmImage: ubuntu-latest }
        strategy:
          runOnce:
            deploy:
              steps:
                - download: current
                  artifact: drop
                - script: echo "deploy to dev"
  - stage: DeployProd
    dependsOn: DeployDev
    condition: succeeded()
    jobs:
      - deployment: deploy
        environment: prod          # approvals configured on this environment
        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo "deploy to prod"
```

### Q5. Microsoft-hosted vs Self-hosted agents?
| | Microsoft-hosted | Self-hosted |
|---|---|---|
| Maintained by | Microsoft (fresh VM every job) | You |
| Private network access | No (public) | Yes |
| Tools | Preinstalled images | You install |
| Parallelism | Limited by purchased/granted parallel jobs | Your agents (needs self-hosted parallel job licence) |

## 🟡 Medium

### Q6. Job vs Deployment job?
- **Job**: general unit of work.
- **Deployment job**: special job that targets an **environment**, auto-downloads artifacts, records deployment history, and supports **strategies** (`runOnce`, `rolling`, `canary`) and lifecycle hooks (`preDeploy`, `deploy`, `routeTraffic`, `postRouteTraffic`, `on: failure/success`).

### Q7. Triggers in Azure DevOps?
```yaml
trigger:                    # CI trigger on push
  branches: { include: [main, release/*] }
  paths: { exclude: [docs/*] }
pr:                         # PR validation
  branches: { include: [main] }
schedules:
  - cron: "0 2 * * *"
    displayName: Nightly
    branches: { include: [main] }
    always: true
resources:
  pipelines:
    - pipeline: upstream
      source: build-pipeline
      trigger: true         # trigger when another pipeline completes
```
Note: GitHub-hosted repos use PR triggers via the Azure Pipelines GitHub app; Azure Repos PR validation uses **branch policy**, not `pr:`.

### Q8. Dependencies and conditions?
```yaml
- stage: Prod
  dependsOn: [Build, Test]
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
- script: ./cleanup.sh
  condition: always()
- script: ./notify.sh
  condition: failed()
```
Other: `succeededOrFailed()`, `canceled()`.

### Q9. What are predefined variables?
`$(Build.BuildId)`, `$(Build.SourceBranchName)`, `$(Build.SourceVersion)` (commit), `$(Build.ArtifactStagingDirectory)`, `$(System.DefaultWorkingDirectory)`, `$(Pipeline.Workspace)`, `$(Agent.TempDirectory)`, `$(System.AccessToken)`.

### Q10. Publish and download artifacts?
```yaml
- publish: $(Build.ArtifactStagingDirectory)/app.zip     # shortcut for PublishPipelineArtifact
  artifact: drop
- download: current
  artifact: drop             # lands in $(Pipeline.Workspace)/drop
```
`PublishBuildArtifacts@1` is the older classic task.

## 🔴 Hard

### Q11. Explain stage/job/step execution and parallelism.
- **Stages** run sequentially by default (use `dependsOn: []` to run in parallel).
- **Jobs** within a stage run in **parallel** by default (use `dependsOn` to order). Each job gets a fresh agent (workspace is clean), so share data via **artifacts** or output variables.
- **Steps** run sequentially in one job on one agent.
- Parallel jobs are limited by the number of **parallel jobs** your org has.

### Q12. What is `strategy: matrix` and `parallel`?
```yaml
strategy:
  matrix:
    linux: { imageName: ubuntu-latest }
    windows: { imageName: windows-latest }
  maxParallel: 2
pool: { vmImage: $(imageName) }
```
`parallel: 3` on a job runs the same job on multiple agents (test sharding).

### Q13. Classic Release vs YAML multi-stage pipelines?
Classic release pipelines (GUI) are legacy: harder to version/review. YAML multi-stage pipelines keep CI and CD as code with PR review, templates, environments and approvals. Microsoft recommends YAML for new work.

---

# 7. Azure DevOps: Variables, Templates and Service Connections

## 🟢 Easy

### Q1. Where can variables be defined?
Inline in YAML, **Pipeline UI variables** (can be secret), **Variable Groups** (Library, shareable), **Key Vault-linked variable groups**, runtime parameters, and output variables from tasks.

### Q2. Three variable syntaxes?
| Syntax | Evaluated | Example |
|---|---|---|
| Macro `$(var)` | At **runtime**, just before the task runs | `echo $(myVar)` |
| Template expression `${{ variables.var }}` | At **compile time** | Used for conditional inserts |
| Runtime expression `$[ variables.var ]` | At runtime, in conditions/variables | `condition: eq(variables['x'], 'y')` |

### Q3. What is a Service Connection?
Secure link from the pipeline to external systems (Azure subscription, ACR, AKS, GitHub, SonarQube). Prefer **Workload Identity Federation** (no secret) with least-privilege scope (resource group level).
```yaml
- task: AzureCLI@2
  inputs:
    azureSubscription: 'sc-azure-prod'
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: az group list -o table
```

### Q4. Parameters vs variables?
**Parameters** are typed, set at queue time, evaluated at **compile time** (template expressions). Variables can change at runtime.
```yaml
parameters:
  - name: environment
    type: string
    default: dev
    values: [dev, test, prod]
```

## 🟡 Medium

### Q5. How do secret variables work?
Secrets are masked in logs and **not automatically passed to scripts as environment variables**. You must map them explicitly:
```yaml
- script: ./deploy.sh
  env:
    DB_PASSWORD: $(dbPassword)     # secret variable mapped to env
```
Better: use **Key Vault** with `AzureKeyVault@2` task or Key Vault-linked variable group, or managed identity.

### Q6. How do you pass a variable between steps and between jobs?
```yaml
# step -> step (same job)
- script: echo "##vso[task.setvariable variable=version]1.2.3"
- script: echo $(version)

# job -> job (output variable)
- job: A
  steps:
    - script: echo "##vso[task.setvariable variable=ver;isOutput=true]1.2.3"
      name: setver
- job: B
  dependsOn: A
  variables:
    ver: $[ dependencies.A.outputs['setver.ver'] ]
  steps:
    - script: echo $(ver)
```
Between stages: `stageDependencies.StageName.JobName.outputs['step.var']`.

### Q7. What are YAML templates and why use them?
Reusable pipeline pieces (steps, jobs, stages) to avoid duplication and enforce standards.
```yaml
# templates/build-steps.yml
parameters:
  - name: nodeVersion
    default: '20.x'
steps:
  - task: NodeTool@0
    inputs: { versionSpec: ${{ parameters.nodeVersion }} }
  - script: npm ci && npm test

# azure-pipelines.yml
steps:
  - template: templates/build-steps.yml
    parameters: { nodeVersion: '18.x' }
```
Templates can live in a **shared repo** (`resources: repositories` + `template: x.yml@templates`).

### Q8. What is `extends` template (secure template)?
The pipeline **must extend** a central template that enforces required steps (scan, compliance) and restricts what teams can add. Combined with the **"Required template" check** on environments/service connections it forces everyone to use the approved pipeline.

### Q9. Variable Group vs Key Vault-linked Variable Group?
A variable group stores values in Azure DevOps. A Key Vault-linked group reads secrets **from Key Vault at run time** (service connection needs `Get/List` secrets permission). Secrets stay centralized and rotate without changing pipelines.

## 🔴 Hard

### Q10. Service connection auth methods and best practice?
| Method | Notes |
|---|---|
| **Workload Identity Federation (OIDC)** | Recommended: no secret, no expiry |
| Service principal + secret/cert | Must rotate before expiry |
| Managed Identity | For self-hosted agents on Azure VMs |
Best practice: one connection per environment, **resource group scope**, **least privilege**, restrict to specific pipelines, add approvals/checks, review in audit log.

### Q11. How do you make a pipeline use different service connections per environment?
```yaml
parameters:
  - name: env
    values: [dev, prod]
variables:
  ${{ if eq(parameters.env, 'prod') }}:
    serviceConnection: sc-prod
  ${{ else }}:
    serviceConnection: sc-dev
steps:
  - task: AzureCLI@2
    inputs:
      azureSubscription: $(serviceConnection)
```
Service connection names must be resolvable at compile time, so use template expressions or parameters.

### Q12. Explain template expression vs macro problem: variable shows empty or literal `$(var)`.
- `$(var)` prints literally if the variable isn't defined at that moment (e.g., set later in the run).
- `${{ variables.x }}` is resolved at compile time, so it **cannot** see values set at runtime by `setvariable`.
- Use `$[ ]` or `$( )` for runtime values; use `${{ }}` only for parameters and compile-time logic.

### Q13. How do you reference another pipeline's artifact?
```yaml
resources:
  pipelines:
    - pipeline: build
      source: MyApp-CI
      trigger:
        branches: [main]
steps:
  - download: build
    artifact: drop
```
Artifact lands in `$(Pipeline.Workspace)/build/drop`.

---

# 8. Azure DevOps: Environments, Approvals and Agents

## 🟢 Easy

### Q1. What is an Environment?
A logical target (dev/test/prod) that tracks **deployment history**, supports **approvals and checks**, and can include resources (Kubernetes namespaces, VMs).

### Q2. What approvals and checks can you add?
Manual approval, **branch control**, business hours, **required template**, invoke Azure Function / REST API, query Azure Monitor alerts, exclusive lock, evaluate artifact (policy). Configure under Environments → ⋮ → Approvals and checks.

### Q3. What is an agent pool?
A group of agents that run jobs. Pools: Azure Pipelines (Microsoft-hosted), or your own self-hosted pools.

## 🟡 Medium

### Q4. How do you set up a self-hosted agent?
1. Create PAT (or use service principal) with *Agent Pools (read & manage)*.
2. Download agent, run `config.sh` (Linux) with org URL, pool and PAT.
3. Run as service: `sudo ./svc.sh install && sudo ./svc.sh start`.
4. Install needed tools (az CLI, Docker, kubectl, Terraform).
For scale: **VM Scale Set agents**, containers, or **Managed DevOps Pools**.

### Q5. Why use self-hosted agents?
Access to private networks (private AKS, databases, on-prem), specific software/hardware, faster builds with persistent caches, compliance, and no hosted-parallelism limit.

### Q6. Exclusive lock check?
Ensures only **one pipeline run deploys to an environment at a time**; others wait. Prevents concurrent deployments conflicting.

### Q7. Branch policies for PR validation?
Repos → Branches → ⋮ → Branch policies: min reviewers, **build validation** (CI pipeline must pass), linked work items, comment resolution, merge strategy limits, status checks, automatic reviewers (path-based).

## 🔴 Hard

### Q8. Pipeline is stuck "waiting for permission" ("This pipeline needs permission to access a resource").
YAML pipelines must be **authorized** to use protected resources (service connections, environments, variable groups, agent pools). Click **View → Permit**, or give the resource "Pipeline permissions" in Security. For non-prod you may "Grant access to all pipelines". For prod, authorize explicitly.

### Q9. How do you secure the agent and pipeline from malicious PRs?
Don't run PR builds from forks with secrets (setting: *Make secrets available to builds of forks* = off), require comments/approval before running fork builds, use **ephemeral agents**, restrict service connection scope, use `extends` templates and "Required template" checks, lock down `System.AccessToken` scope, protect `main` with policies.

### Q10. Scale agents automatically?
Use **VMSS agent pools** (Azure DevOps manages scale-up/down based on queue), **Managed DevOps Pools** (managed service, VNet injection), or Kubernetes (KEDA-based agent scaling). Choose "single use" agents for clean, secure builds.

---

# 9. Azure DevOps: Troubleshooting and Error Handling

## 🟢 Easy

### Q1. How do you debug a failed pipeline?
1. Open the run → failed step → read the logs (look for `##[error]`).
2. Re-run with **"Enable system diagnostics"** (or set variable `system.debug: true`).
3. Download full logs (⋮ → Download logs).
4. Add debug steps: `printenv | sort` (careful with secrets), `ls -R $(Pipeline.Workspace)`.
5. Test the script locally in the same container/OS.

### Q2. Error: "No hosted parallelism has been purchased or granted".
Free Microsoft-hosted parallel jobs aren't enabled for your org. Request the **free grant** (form) or purchase parallel jobs, or use a **self-hosted agent** (still needs a self-hosted parallel job; 1 free).

### Q3. Pipeline not triggering. Why?
Trigger `branches/paths` filter doesn't match, YAML syntax error, `trigger: none` set, pipeline disabled, PR trigger only valid for GitHub repos (Azure Repos needs branch policy), wrong default branch/YAML path, commit has `[skip ci]`, or CI triggers overridden in UI settings.

## 🟡 Medium

### Q4. "Could not find a pool with name X" / "No agent found in pool".
Pool name typo, no permission on pool for the pipeline, agents **offline** (service stopped, PAT expired, VM down), required **demands** (capabilities) not met. Check Organization Settings → Agent pools → Agents.

### Q5. Error: "Service connection could not be found / not authorized".
Wrong name, different project, connection not shared, pipeline not permitted (Security → pipeline permissions). Approve the pending permission on the run page.

### Q6. Service connection fails with "secret has expired" or `AADSTS7000222`.
The service principal secret/certificate expired. Create a new secret in Entra app registration, update the connection (or recreate), or **convert to Workload Identity Federation** to avoid expiry.

### Q7. `AuthorizationFailed` during `az` / Terraform deployment.
The service connection's identity lacks RBAC. Verify role assignment and scope (`az role assignment list --assignee <appId> --all`), propagation delay, resource provider registration (`az provider register`), Azure Policy deny, and for Terraform state: `Storage Blob Data Contributor` on the state container.

### Q8. Variable is empty in script or secret not available.
Secret variables must be mapped via `env:`. Check variable scope (stage/job), spelling/case, variable group authorization for the pipeline, Key Vault access policy/RBAC for the connection, and whether you used `${{ }}` (compile time) for a runtime value.

### Q9. YAML validation errors, e.g. "A template expression is not allowed in this context" / "Unexpected value".
Indentation wrong, tabs used, unsupported expression location, missing required property, wrong template path. Use the editor's **Validate** / **Download full YAML** (Preview) to see the expanded pipeline.

### Q10. Artifacts not found in deploy stage.
Using `download: current` with wrong artifact name, artifact published in a **different pipeline**, deployment jobs auto-download only *current* run artifacts, path mismatch under `$(Pipeline.Workspace)/<artifact>`, or retention/cleanup removed an old artifact.

## 🔴 Hard

### Q11. How do you handle errors and retries in Azure Pipelines?
```yaml
steps:
  - task: AzureCLI@2
    retryCountOnTaskFailure: 3          # retry flaky task
    timeoutInMinutes: 15
    inputs: { azureSubscription: sc-dev, scriptType: bash, scriptLocation: inlineScript,
              inlineScript: ./integration-tests.sh }

  - script: ./optional-lint.sh
    continueOnError: true               # warn but continue (job shows "partially succeeded")

  - script: ./collect-logs.sh
    condition: failed()

  - script: ./cleanup.sh
    condition: always()
```
Deployment jobs can also use `on: failure:` hook to **rollback**:
```yaml
strategy:
  runOnce:
    deploy: { steps: [ ... ] }
    on:
      failure:
        steps:
          - script: ./rollback.sh
```
In bash use `set -euo pipefail`; in PowerShell use `$ErrorActionPreference = 'Stop'`.

### Q12. Task passes but script actually failed (pipeline is green but deployment is broken). Why?
Script didn't return a non-zero exit code (e.g., pipe hides error, PowerShell without `$ErrorActionPreference='Stop'`, command inside `||`). Use `set -euo pipefail`, `failOnStderr` carefully, check `$LASTEXITCODE` in PowerShell, and add **post-deployment smoke tests**.

### Q13. Pipeline hangs or is cancelled/timeouts.
Interactive prompt (command waiting for input; use `-y`, `--yes`, `--no-input`), agent lost communication (agent crashed, network), long-running tests (set `timeoutInMinutes`), default timeout reached (60 min for Microsoft-hosted private projects), deadlocked processes. Check agent diagnostic logs `_diag/` on self-hosted agents.

### Q14. "Agent lost communication with the server" on a self-hosted agent.
Agent machine ran out of memory/CPU/disk, was rebooted, network/proxy firewall to `dev.azure.com`, or killed by OOM. Check `_diag` logs, VM metrics, disk (`df -h`), and run agent as a service with auto restart; use ephemeral agents.

### Q15. Disk full on self-hosted agent: "No space left on device".
Clean `_work` folders (set **workspace clean** option: `workspace: clean: all`), prune Docker (`docker system prune -af`), cleanup caches/old agent versions, schedule a cleanup pipeline, use ephemeral agents/larger disks.

### Q16. Terraform in pipeline: "Error acquiring the state lock".
A previous run crashed/cancelled and left a lock on the state (Azure Blob lease). Confirm nobody else is running, then `terraform force-unlock <LOCK_ID>` (or break blob lease). Prevent with exclusive lock checks / concurrency control and pipeline timeouts.

---

# 10. Deployment Strategies and Release Management

## 🟢 Easy

### Q1. What are the common deployment strategies?
| Strategy | How | Pros | Cons |
|---|---|---|---|
| **Recreate** | Stop old, start new | Simple | Downtime |
| **Rolling** | Replace instances in batches | No downtime, cheap | Mixed versions, slow rollback |
| **Blue-Green** | Two identical environments; switch traffic | Instant rollback | Double cost |
| **Canary** | Send small % of traffic to new version | Low risk, real feedback | More complexity/monitoring |
| **A/B testing / Feature flags** | Enable features per user group | Decouple deploy from release | Flag management |

### Q2. What is a rollback? What are the options?
Returning to a previous working version: redeploy the previous artifact/image tag, `helm rollback`, `kubectl rollout undo`, swap App Service slot back, switch traffic back in blue-green, or revert the Git commit and re-run pipeline (**roll-forward**).

## 🟡 Medium

### Q3. How do you do zero-downtime deployment to Azure App Service?
Deploy to a **staging slot** → warm up and smoke test → **swap** into production → if issues, swap back. Slot settings (sticky) stay with the slot.
```yaml
- task: AzureWebApp@1
  inputs: { azureSubscription: sc-prod, appName: myapp, deployToSlotOrASE: true,
            resourceGroupName: rg-app, slotName: staging, package: $(Pipeline.Workspace)/drop/app.zip }
- task: AzureAppServiceManage@0
  inputs: { azureSubscription: sc-prod, Action: 'Swap Slots', WebAppName: myapp,
            ResourceGroupName: rg-app, SourceSlot: staging }
```

### Q4. Canary in Kubernetes with Azure DevOps?
```yaml
strategy:
  canary:
    increments: [10, 50]
    deploy:  { steps: [ ... deploy canary pods ... ] }
    on:
      success: { steps: [ ... promote ... ] }
      failure: { steps: [ ... reject canary ... ] }
```
Often combined with a service mesh/ingress (Istio, NGINX, Flagger, Argo Rollouts) for traffic splitting.

### Q5. What are smoke tests and health checks after deploy?
Quick tests verifying the app is alive (`curl -f https://app/health`, key API calls). Pipeline should **fail and rollback** if smoke tests fail.
```bash
for i in {1..10}; do curl -fs https://myapp/health && exit 0; sleep 10; done; exit 1
```

## 🔴 Hard

### Q6. How do you design a promotion model (Dev → QA → Staging → Prod)?
Build once → push immutable, versioned artifact (image tag = commit SHA) → deploy to each environment using the **same artifact** with environment-specific config (variables/Key Vault) → automated tests per stage → **approvals** for prod → deployment history/audit → monitoring and automatic rollback on failed health checks.

### Q7. GitOps vs push-based CI/CD?
- **Push-based**: pipeline runs `kubectl/helm` against the cluster (needs cluster credentials in CI).
- **GitOps** (Flux, Argo CD): Git holds desired state; an in-cluster agent **pulls** and reconciles. Benefits: no cluster credentials in CI, drift detection, easy rollback (`git revert`), full audit.

### Q8. What are feature flags and why important for CI/CD?
Toggle features on/off at runtime without redeploying. Allows merging incomplete work to main (trunk-based), gradual rollouts, quick "kill switch" instead of rollback. Tools: Azure App Configuration, LaunchDarkly, Unleash.

### Q9. How do you handle database + app releases without downtime?
Expand/contract pattern: (1) add new column/table (backward compatible) → (2) deploy app that works with both → (3) migrate data → (4) remove old structure in later release. Never ship a destructive migration together with the app that needs the old schema.

---

# 11. Docker, ACR and AKS in Pipelines

## 🟡 Medium

### Q1. Build and push a Docker image to ACR (Azure DevOps).
```yaml
- task: Docker@2
  inputs:
    containerRegistry: 'sc-acr'
    repository: 'myapp'
    command: buildAndPush
    Dockerfile: '**/Dockerfile'
    tags: |
      $(Build.BuildId)
      latest
```
Prefer immutable tags (commit SHA / build ID) over `latest` for deployments.

### Q2. Build and push to ACR (GitHub Actions).
```yaml
- uses: azure/login@v2
  with: { client-id: ${{ secrets.AZ_CLIENT_ID }}, tenant-id: ${{ secrets.AZ_TENANT_ID }}, subscription-id: ${{ secrets.AZ_SUB_ID }} }
- run: az acr login --name myacr
- uses: docker/build-push-action@v6
  with:
    context: .
    push: true
    tags: myacr.azurecr.io/myapp:${{ github.sha }}
    cache-from: type=gha
    cache-to: type=gha,mode=max
```
Or `az acr build` to build inside ACR without a Docker daemon on the runner.

### Q3. Deploy to AKS with Helm or kubectl.
```yaml
# GitHub Actions
- uses: azure/aks-set-context@v4
  with: { resource-group: rg-aks, cluster-name: aks-prod }
- run: |
    helm upgrade --install myapp ./chart \
      --namespace prod --create-namespace \
      --set image.tag=${{ github.sha }} --atomic --timeout 5m
```
`--atomic` automatically rolls back if the upgrade fails.

```yaml
# Azure DevOps
- task: HelmDeploy@0
  inputs:
    connectionType: Azure Resource Manager
    azureSubscription: sc-prod
    azureResourceGroup: rg-aks
    kubernetesCluster: aks-prod
    command: upgrade
    chartType: FilePath
    chartPath: ./chart
    releaseName: myapp
    overrideValues: image.tag=$(Build.BuildId)
    arguments: --atomic --timeout 5m
```

### Q4. Dockerfile best practices for CI?
Multi-stage builds (small final image), pin base image versions/digests, order layers for cache (copy dependency files first), run as **non-root**, `.dockerignore`, scan image (Trivy), don't bake secrets into images.

## 🔴 Hard

### Q5. `ImagePullBackOff` after deployment from pipeline. Why?
Wrong image name/tag (tag not pushed), AKS can't pull from ACR (not attached: `az aks update --attach-acr`, or `AcrPull` missing), private networking (ACR private endpoint DNS), registry credentials/secret missing, image architecture mismatch (arm vs amd64).

### Q6. Helm release stuck in `pending-upgrade` / "another operation is in progress".
A previous upgrade was interrupted. `helm history myapp`, `helm rollback myapp <rev>`, or if stuck, delete the pending release secret/`helm uninstall` then reinstall (careful with data). Use `--atomic`, `--timeout` and exclusive locks to avoid concurrent upgrades.

### Q7. Deployment succeeded in the pipeline but pods crash. How should the pipeline detect it?
Use `kubectl rollout status deployment/myapp --timeout=300s` (fails if rollout isn't healthy), readiness/liveness probes, `helm --wait/--atomic`, post-deploy smoke tests, and on failure collect `kubectl describe pod` / `logs` then rollback (`kubectl rollout undo`).

### Q8. How do you authenticate pipeline to AKS without storing kubeconfig secrets?
Use OIDC/WIF login → `az aks get-credentials` with **Azure AD + Azure RBAC for Kubernetes**, using `kubelogin` for non-interactive login. Give the identity *Azure Kubernetes Service RBAC Writer* scoped to a namespace. For private clusters use self-hosted runners/agents or `az aks command invoke`.

---

# 12. Terraform / IaC in Pipelines

## 🟡 Medium

### Q1. Typical Terraform pipeline flow?
```
PR opened → fmt/validate → tflint/checkov scan → terraform plan (comment on PR)
→ review → merge to main → plan (saved) → approval → apply (same plan file)
```
Apply the **exact saved plan** (`terraform plan -out=tfplan` → `terraform apply tfplan`) so what was reviewed is what is applied.

### Q2. Terraform GitHub Actions example.
```yaml
jobs:
  terraform:
    runs-on: ubuntu-latest
    permissions: { id-token: write, contents: read, pull-requests: write }
    env:
      ARM_USE_OIDC: true
      ARM_CLIENT_ID: ${{ secrets.AZ_CLIENT_ID }}
      ARM_TENANT_ID: ${{ secrets.AZ_TENANT_ID }}
      ARM_SUBSCRIPTION_ID: ${{ secrets.AZ_SUB_ID }}
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - run: terraform init
      - run: terraform fmt -check
      - run: terraform validate
      - run: terraform plan -out=tfplan -input=false
      - if: github.ref == 'refs/heads/main'
        run: terraform apply -auto-approve tfplan
```

### Q3. Why remote state and locking?
Local state can be lost and can't be shared. Remote state in **Azure Storage** (blob container, with RBAC and versioning) keeps a single source of truth; **state locking** (blob lease) prevents two applies at once. Never commit `.tfstate` (it can contain secrets).

### Q4. Terraform backend config in pipeline?
```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "sttfstate001"
    container_name       = "tfstate"
    key                  = "prod/app.tfstate"
    use_oidc             = true
  }
}
```

## 🔴 Hard

### Q5. Plan shows unexpected changes/drift. What do you do?
Someone changed resources manually (drift) or provider/module version changed. Investigate `terraform plan` diff, check Activity Log for who changed it, either import/accept change in code or re-apply to restore. Prevent with RBAC (read-only for humans), Azure Policy, drift detection pipeline (scheduled plan that alerts on changes).

### Q6. How do you manage many environments with Terraform in CI/CD?
Separate state per environment (different `key`), reusable **modules**, environment `tfvars` files, separate service connections/identities per environment, pipeline stages with approvals for prod, version-pinned modules/providers (`.terraform.lock.hcl` committed).

### Q7. Common Terraform pipeline errors?
| Error | Cause / Fix |
|---|---|
| `Error acquiring the state lock` | Previous run crashed → `terraform force-unlock` after verifying |
| `AuthorizationFailed` | Missing RBAC for the pipeline identity |
| `This request is not authorized to perform this operation` (storage) | Missing `Storage Blob Data Contributor` or storage firewall blocks runner |
| `Provider version constraints` / lock file mismatch | Run `terraform init -upgrade`, commit lock file |
| `Resource already exists` | Import it: `terraform import` or use `import` block |
| Plan differs between PR and apply | Not using saved plan; apply from the reviewed `tfplan` |

### Q8. How do you protect `terraform apply` to prod?
Separate plan and apply jobs; apply uses environment with **manual approval**, only runs from `main`, identity scoped to the target resource group/subscription, policy-as-code scan (Checkov/OPA/Sentinel) before apply, exclusive lock/concurrency group, and state storage secured with private endpoint + RBAC.

---

# 13. Pipeline Security (DevSecOps)

## 🟡 Medium

### Q1. What is DevSecOps / "shift left"?
Adding security checks early in the pipeline instead of only before release: scanning code, dependencies, images, IaC and secrets on each commit/PR.

### Q2. Types of security scans?
| Scan | What | Tools |
|---|---|---|
| **SAST** | Static code analysis | CodeQL, SonarQube, Semgrep |
| **SCA** | Vulnerable dependencies | Dependabot, Snyk, OWASP Dependency-Check |
| **Secret scanning** | Leaked keys/tokens | GitHub secret scanning, Gitleaks, GHAS for ADO |
| **Container scan** | Image CVEs | Trivy, Defender for Containers, Grype |
| **IaC scan** | Misconfigurations | Checkov, tfsec/Trivy, Terrascan |
| **DAST** | Running app attack tests | OWASP ZAP |

### Q3. How do you avoid hardcoded secrets?
Use secret stores (GitHub Secrets, Azure DevOps secret variables, **Key Vault**), **OIDC/Managed Identity** instead of passwords, secret scanning + push protection, pre-commit hooks (gitleaks), rotate on exposure. If a secret was committed: **rotate it immediately** (removing from Git history is not enough).

## 🔴 Hard

### Q4. What is software supply chain security?
Protecting everything that goes into the build: dependencies, actions/tasks, base images, build system. Practices: pin dependencies and actions to SHA/digest, generate **SBOM**, sign images (Cosign/Notation) and verify at deploy (admission policy), artifact provenance (**SLSA**, GitHub artifact attestations), private/trusted registries, least-privilege tokens.

### Q5. How do you enforce that every pipeline runs security scans?
- GitHub: **required workflows** / rulesets at org level, reusable workflows, branch protection requiring status checks, CODEOWNERS on `.github/workflows/`.
- Azure DevOps: **`extends` template + "Required template" check** on service connections/environments, branch policies, pipeline decorators.

### Q6. Least privilege for pipelines: checklist.
1. Workflow/job `permissions` minimal; read-only default token.
2. Separate identities per environment, **resource-group-scoped** RBAC.
3. OIDC instead of long-lived secrets.
4. Approvals + branch restrictions for prod.
5. Ephemeral self-hosted runners/agents, patched and isolated.
6. No secrets in logs; mask values; avoid `set -x` with secrets.
7. Audit logs reviewed; alerts on service connection changes.

### Q7. A secret was printed in the logs. What do you do?
Treat it as **compromised**: rotate the secret immediately, delete/redact the logs and run, find the cause (echo, debug mode, error message, base64-transformed values that bypass masking), add masking (`::add-mask::` in GitHub, `##vso[task.setsecret]` in Azure DevOps), and review who had access to the logs.

---

# 14. GitHub Actions vs Azure DevOps

| Feature | GitHub Actions | Azure DevOps Pipelines |
|---|---|---|
| Config location | `.github/workflows/*.yml` | `azure-pipelines.yml` (any path) |
| Building blocks | Workflow → Job → Step | Pipeline → Stage → Job → Step |
| Reusable code | Reusable workflows, composite actions, Marketplace actions | Templates (steps/jobs/stages), extends, tasks |
| Triggers | `on:` events (rich: issues, releases, PR comments) | `trigger`, `pr`, `schedules`, `resources` |
| Variables | `env`, `vars`, `secrets`, contexts `${{ }}` | variables, variable groups, `$(var)`, `${{ }}`, `$[ ]` |
| Approvals | Environments (required reviewers) | Environments + Approvals & Checks (very rich) |
| Cloud auth | OIDC via `azure/login` | Service connections (WIF recommended) |
| Agents | GitHub-hosted / self-hosted / ARC | Microsoft-hosted / self-hosted / VMSS / Managed DevOps Pools |
| Artifacts | upload/download-artifact | `publish` / `download`, Azure Artifacts feeds |
| Boards/work items | GitHub Issues/Projects | Azure Boards (strong planning) |
| Best for | Open source, GitHub-centric teams, huge Marketplace | Enterprise governance, mixed on-prem/Azure, traceability |

### Q1. When would you pick one over the other?
- **GitHub Actions**: code already on GitHub, community actions, simple setup, OIDC, GHAS security features.
- **Azure DevOps**: enterprise processes, advanced approvals/checks, work item traceability, existing ADO investment, complex release governance.
Many companies use **both** (GitHub for code, ADO for boards/release) or migrate gradually.

### Q2. Concept mapping (to explain migration).
| GitHub Actions | Azure DevOps |
|---|---|
| `runs-on` | `pool` / `vmImage` |
| `uses: action` | `task:` |
| `run:` | `script:` / `bash:` / `pwsh:` |
| `needs:` | `dependsOn:` |
| `if:` | `condition:` |
| `environment:` | `environment:` in deployment job |
| `secrets.X` | Secret variable / Key Vault / variable group |
| `concurrency` | Exclusive lock check / `lockBehavior` |
| `workflow_call` | `template:` |
| `matrix` | `strategy: matrix` |
| Artifacts upload/download | `publish` / `download` |
| `GITHUB_TOKEN` | `System.AccessToken` |

---

# 15. Scenario Questions

### S1. Production deployment failed halfway. What do you do?
1. Stop: pause further rollouts, communicate with stakeholders.
2. Check pipeline logs, deployment status, app/infra health, monitoring alerts.
3. **Rollback** to last known good (previous image tag, helm rollback, slot swap back, traffic switch).
4. Verify with smoke tests and monitoring.
5. Root cause analysis (RCA) → fix in a branch → test in lower envs → redeploy.
6. Improve pipeline: better health checks, canary, automatic rollback, alerts.

### S2. Pipeline worked yesterday and fails today without code change. How do you investigate?
Check what changed externally: expired secret/certificate/PAT, runner/agent image update (`ubuntu-latest` moved to a new version), **unpinned dependency or action version**, upstream registry/package outage, API rate limits, Azure policy/RBAC change, quota exceeded, DNS/network change. Compare last good and failing run logs; pin versions.

### S3. Design CI/CD for a microservices app on AKS with 10 services.
- Monorepo or multi-repo; **path filters** to build only changed services.
- Reusable pipeline template/workflow for build → test → scan → push image (tag = commit SHA).
- GitOps (Flux/Argo) or Helm deploy per service; environments dev → staging → prod with approvals.
- Secrets in Key Vault (CSI driver + Workload Identity), OIDC auth, ACR with private endpoint.
- Canary/rolling with health probes, automatic rollback, monitoring and alerts (Prometheus/Grafana, Azure Monitor).
- Self-hosted runners/agents in the VNet for private cluster access.

### S4. Developers complain builds take 40 minutes. How do you speed up?
Profile each step; cache dependencies and Docker layers; run tests in parallel/shard; build only changed modules; use bigger or self-hosted runners with warm caches; remove redundant steps; use multi-stage Docker builds; run slow integration tests nightly or after merge; fail fast (lint/unit tests first).

### S5. Prod deploy must require approval from two people and only from `main`.
- GitHub: environment `production` → required reviewers (2 people/team) + deployment branch restriction `main` + branch protection.
- Azure DevOps: environment `prod` → **Approvals** (two approvers, "minimum required" = 2) + **Branch control** check (`refs/heads/main`) + service connection restricted to that pipeline.

### S6. How do you manage environment-specific configuration?
Keep code same; inject config via environment variables/Helm values per environment (`values-dev.yaml`, `values-prod.yaml`), GitHub Environments / ADO variable groups, Azure App Configuration + Key Vault for secrets. Never create different builds per environment.

### S7. A junior engineer accidentally pushed a secret to Git. Steps?
Revoke/rotate the secret immediately → check access logs for misuse → remove from history if required (`git filter-repo`/BFG) and force-push with team coordination → enable push protection/secret scanning/pre-commit hooks → document and train.

### S8. Pipeline needs to deploy to on-prem servers/private network resources. Options?
Self-hosted runners/agents inside the network (outbound HTTPS only to GitHub/Azure DevOps), VPN/ExpressRoute with self-hosted agent in Azure VNet, Azure DevOps **Environments with VM resources** (agent installed on target servers), Azure Arc, or SSH/WinRM deployments via a jump host.

### S9. Migrate Jenkins/classic Azure DevOps pipelines to GitHub Actions. Approach?
Inventory pipelines → map concepts (see table) → use **GitHub Actions Importer** to auto-convert and audit → start with low-risk pipelines → replace secrets with OIDC → create reusable workflows/templates → run old and new in parallel → cut over → decommission.

### S10. How do you measure CI/CD success?
**DORA metrics**: Deployment frequency, Lead time for changes, Change failure rate, Mean time to restore (MTTR). Also build duration, flaky test rate, pipeline success rate, time in approval queue.

---

# 16. Quick Cheat Sheet

### Memory tricks
- **CI** = build + test on every commit. **Continuous Delivery** = manual release click. **Continuous Deployment** = fully automatic.
- **Build once, deploy many**: same artifact through all environments.
- GitHub **jobs** run on *different machines*: share via **artifacts/outputs**.
- **`GITHUB_TOKEN` events don't trigger workflows** (loop prevention).
- **OIDC** = no stored secret; the **subject must match exactly** (branch vs environment).
- Azure DevOps: `$(x)` runtime, `${{ x }}` compile-time, `$[ x ]` runtime expression.
- ADO **secret variables are not passed to scripts automatically**: use `env:`.
- YAML pipeline needs **Permit** to use a service connection/environment.
- **Exclusive lock / concurrency** = no two deployments at once.
- Rollback options: previous artifact, `helm rollback`, `kubectl rollout undo`, slot swap, traffic switch.
- Terraform: **plan saved → approve → apply the same plan**; remote state + lock.

### Common commands
| Task | Command |
|---|---|
| Helm install/upgrade | `helm upgrade --install app ./chart -n ns --atomic --timeout 5m` |
| Helm rollback | `helm history app` → `helm rollback app <rev>` |
| K8s rollout status | `kubectl rollout status deploy/app --timeout=300s` |
| K8s rollback | `kubectl rollout undo deploy/app` |
| ACR login | `az acr login -n myacr` |
| Attach ACR to AKS | `az aks update -n aks -g rg --attach-acr myacr` |
| Build in ACR | `az acr build -t app:$SHA -r myacr .` |
| Role assignment | `az role assignment create --assignee <id> --role Contributor --scope <scope>` |
| List role assignments | `az role assignment list --assignee <id> --all -o table` |
| Terraform unlock | `terraform force-unlock <LOCK_ID>` |
| Trigger GH workflow | `gh workflow run deploy.yml -f environment=prod` |
| View GH run logs | `gh run list`, `gh run view <id> --log-failed` |
| Run ADO pipeline | `az pipelines run --name MyPipeline --branch main` |

### Interview answer template for "Tell me about your CI/CD pipeline"
1. **Trigger**: PR validation and merge to main.
2. **Build/Test/Scan**: build, unit tests, SAST/SCA, image scan.
3. **Package**: versioned image/artifact to ACR/Artifacts.
4. **Deploy**: dev automatic → staging → prod with approval, using OIDC/service connection with least privilege.
5. **Verify**: health checks, smoke tests, monitoring.
6. **Rollback & Observability**: automatic rollback on failure, alerts, logs.
7. **Results**: *"This reduced our release time from X to Y and manual errors by Z."* (use your real numbers)

---

### How to use this guide
1. Read **Easy** and explain each answer in your own words.
2. Build a small sample app and create the **same pipeline in both GitHub Actions and Azure DevOps** (build → Docker → ACR → AKS/App Service).
3. Practice **breaking** pipelines on purpose (wrong secret, missing permission, expired credential, bad YAML, failing test) and fixing them.
4. For **Hard** and **Scenario** questions, draw the flow and explain trade-offs and rollback plans.

Good luck! 🚀
