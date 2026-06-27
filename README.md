# 🚀 Serverless Uptime Monitoring Bot

## 📌 Project Overview
This project is a high-performance, serverless monitoring bot built with **Go** and deployed via **AWS SAM (Serverless Application Model)**. It acts as an automated Site Reliability Engineering (SRE) tool designed to monitor the health, uptime, and latency of critical APIs.

To safely simulate real-world production failures without impacting live systems, this project integrates with **Amazon API Gateway**. By using API Gateway's Mock Integrations, we create controlled endpoints that intentionally return HTTP errors (like 500 Internal Server Error) or simulate high latency, proving the bot's resilience and alerting capabilities.

---

## ⚙️ How It Works & Architecture
1. **Amazon EventBridge:** Triggers an AWS Lambda function on a scheduled cron expression (e.g., every 5 minutes).
2. **AWS Lambda (Go):** Spawns native *goroutines* and *channels* to perform concurrent HTTP health checks against the target APIs, minimizing execution time.
3. **Amazon API Gateway (Mock Targets):** Serves as the testing ground, exposing endpoints configured to simulate healthy responses, timeouts, and server crashes.
4. **Amazon SES:** If an endpoint returns a non-200 status code or exceeds the latency threshold, Lambda formats an SRE alert and sends it via email.

---

## ✨ Features
* **High Concurrency:** Fast execution utilizing Go's lightweight concurrency model (*goroutines*).
* **Smart Thresholds:** Monitors both HTTP status codes and custom response latency limits.
* **Production-Ready Alerting:** Email alerts containing target URL, status code, response time, and timestamp.
* **Infrastructure as Code (IaC):** AWS Lambda, EventBridge rules, and IAM policies are provisioned via AWS SAM templates.
* **Controlled Chaos Engineering:** Uses AWS API Gateway Mock Integrations to safely validate the monitoring logic.

---

## 🛠️ Prerequisites
Before running or deploying this project, ensure you have the following installed and configured:
* **Go** (v1.21 or higher)
* **Docker Desktop** (Required by SAM for local testing)
* **AWS CLI** configured with appropriate IAM permissions
* **AWS SAM CLI**
* **Verified Identity in Amazon SES:** An email address verified in your AWS Console.
* **Mock API Endpoints:** Set up in your AWS API Gateway to test success and failure scenarios.

---

## 🚀 Getting Started

### 1. Clone the repository & Install dependencies
```bash
git clone <your-repository-url>
cd serverless-uptime-monitor
go mod tidy
