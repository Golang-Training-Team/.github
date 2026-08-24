# 👋 Welcome to Golang Training Team

We are an engineering training initiative dedicated to mastering production-grade **Go backend development**, **cloud-native microservices**, and **modern DevOps practices** on **AWS**.

---

## 🎯 Our Mission

The **Golang Training Team** was established to bridge the gap between theoretical knowledge and enterprise-grade software engineering. Our goals are to practice and master:

- **Idiomatic Go & Clean Architecture:** Writing robust, testable, and maintainable Go code (Go 1.25+).
- **Cloud-Native Microservices:** Building scalable, event-driven architectures with AWS ECS Fargate, Lambda, DynamoDB, SQS, and EventBridge.
- **Enterprise Engineering Standards:** Enforcing strict Definition of Done (DoD), automated CI/CD pipelines (Buildkite), Infrastructure as Code (CloudFormation & AWS CDK Go), and end-to-end observability.

---

## 💳 What We Build: Project FinCard

Our primary hands-on project is **FinCard** — an enterprise-grade credit card lifecycle simulation platform. 

The project models the end-to-end operations of modern digital credit cards:
1. **Onboarding & Underwriting:** Customer KYC, risk scoring, and automated credit decisioning.
2. **Card Issuance & Core Ledger:** Virtual card lifecycle, limit management, and immutable double-entry transaction posting.
3. **Billing, Repayments & Settlement:** Installment plans, serverless monthly statement generation, and idempotent debt repayment.

---

## 📂 Key Repositories

- **[`docs`](https://github.com/Golang-Training-Team/docs):** Central documentation, delivery roadmap, and architecture specifications.
- **[`pkg`](https://github.com/Golang-Training-Team/pkg):** Shared foundational packages (`errors`, `logger`, `middleware`).
- **Core Services:**
  - [`fincard-customer-credit-service`](https://github.com/Golang-Training-Team/fincard-customer-credit-service) — Customer KYC & Credit Underwriting.
  - [`fincard-card-ledger-service`](https://github.com/Golang-Training-Team/fincard-card-ledger-service) — Virtual Cards & Transaction Ledger.
  - [`fincard-billing-payment-service`](https://github.com/Golang-Training-Team/fincard-billing-payment-service) — Installments & Payment Processing.
- **Blueprints & Tooling:**
  - [`sample-service`](https://github.com/Golang-Training-Team/sample-service) & [`sample-worker`](https://github.com/Golang-Training-Team/sample-worker) — ECS and Lambda starter templates.
  - [`fincard-agent-skills`](https://github.com/Golang-Training-Team/fincard-agent-skills) — CI/CD review playbooks and automated workflows.

---

*Continuous learning, high code quality, and engineering excellence.* 🚀
