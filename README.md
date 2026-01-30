# action-monitored (Trigger Repository)

## 📌 Overview
This repository serves as the **Action Source** for the GithubWebhook Repo. Its primary purpose is to host the GitHub Actions and file activities that trigger webhooks, which are then captured and displayed by the core [webhook-repo](YOUR_WEBHOOK_REPO_LINK_HERE).

## 🛠 Role in the System
This repository is configured to trigger events that provide data to the monitoring dashboard. It simulates a real-world development environment by generating the following events:
- **Push Events:** Triggered on every commit to the `main` branch.
- **Pull Request Events:** Triggered when PRs are opened or updated.
- **Workflow Dispatch:** Used to test GitHub Action status monitoring.

## 🚀 Configured Actions
Inside `.github/workflows/`, I have implemented automated scripts to:
1. **Validate Code:** Runs basic linting/testing on every push.
2. **Webhook Dispatch:** Ensures that GitHub's internal event system is successfully firing payloads to the configured listener URL.

## ⚙️ How to Trigger Events
To see the monitoring system in action, perform any of the following:
1. **Push a change:**
   ```bash
   git commit -m "Test: Triggering Webhook" --allow-empty
   git push origin main
