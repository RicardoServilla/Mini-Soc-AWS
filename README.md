# Mini-SOC on AWS: Cloud Security Log Analyzer

## 🎯 Objective
Detect suspicious login attempts from logs stored in AWS S3 using Python and serverless AWS services. This project simulates a miniature SOC (Security Operations Center) focused on Cloud Security.

## 🏗️ Architecture
- **Collection:** Python script generates simulated login logs (JSON) and uploads them to S3.
- **Analysis:** AWS Lambda reads the logs from S3, applies detection rules, and generates alerts.
- **Alerting:** Amazon SNS sends an email notification when a threat is detected.
- **Monitoring:** AWS CloudWatch records metrics and execution logs.

## 🛠️ Technologies
- Python 3 + boto3
- AWS S3, Lambda, IAM, SNS, CloudWatch
- Git/GitHub
- PyTest (for testing)

## 📋 Project Status
- [x] Phase 1: Preparation (repository + README)
- [ ] Phase 2: Log collection (Python → S3)
- [ ] Phase 3: Log analysis (threat detection)
- [ ] Phase 4: Cloud automation (Lambda + SNS + CloudWatch)
- [ ] Phase 5: Final documentation and portfolio

## 👤 Author
Ricardo B. Servilla
- LinkedIn: [linkedin.com/in/ricardo-servilla](https://linkedin.com/in/ricardo-servilla)
- GitHub: [github.com/RicardoServilla](https://github.com/RicardoServilla)
