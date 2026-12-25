---
name: shipping-and-launch
description: >-
  Governs production releases with pre-launch checklists, feature-flag lifecycles,
  staged rollouts, post-launch monitoring, and instant rollback runbooks. Use when
  deploying a feature, running a release checklist, or rolling out behind feature flags.
license: MIT
compatibility: CI/CD pipelines, Docker/Kubernetes/Cloudflare Workers, feature flags
metadata:
  author: Henry
  version: "1.1.0"
  category: systems-and-backend
allowed-tools: read_file write_file edit_file run_command
---

# Shipping & Launch

## Overview

Ensures production releases ship safely behind feature flags with staged traffic ramps, live SLO monitoring, and a tested instant rollback path.

Follow `references/shared/git-policy.md` for commits, and see [eval-cases.md](references/eval-cases.md).

## When to Use

- **Use when:** Preparing a production deploy, launching a risky feature, or planning a staged rollout/rollback.
- **NOT for:** Building Dockerfiles or CI workflows (use `docker-devops-release-architect`).

## Core Process

1. **Pass Pre-Launch Gate:** Confirm production build, expand-and-contract DB migrations, localhost/staging QA (`qa-test-automation-governor`), and a documented rollback command.
2. **Gate Risky Changes with Feature Flags:** Wrap new/risky paths behind flags with a clear owner and removal date; clean up stale flags after 100% rollout.
3. **Execute Staged Rollout:** Ramp traffic (`canary -> 10% -> 50% -> 100%`) while monitoring 5xx error rates, p99 latency, and logs (`observability-and-instrumentation`).
4. **Trigger Instant Rollback on SLO Breach:** If error rate or latency crosses threshold, flip the flag kill-switch or redeploy the previous immutable artifact tag immediately.
5. **Post-Launch Sign-Off:** Record release version, metrics window, and follow-up cleanup tasks.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Ship straight to 100%; we tested locally." | Prod traffic, data skew, and third-party limits expose failures only under live load. |
| "We'll write the rollback steps if something breaks." | Incidents are the worst time to invent rollback commands; verify rollback before launch. |

## Red Flags

- Deploying breaking schema drops alongside new application code in one step.
- Launching without a feature-flag kill switch or previous artifact tag.

## Verification

- [ ] Pre-launch checklist, rollback command, and post-launch SLO window verified ([eval-cases.md](references/eval-cases.md)).
