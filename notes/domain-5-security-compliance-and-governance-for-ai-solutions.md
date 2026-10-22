# Domain 5: Security, Compliance, and Governance for AI Solutions (14%)

This domain covers securing an AI system on AWS (identity, encryption, private networking, AI-specific threats, grounding) and governing it (proving it follows policy and regulation). Most questions are service-matching: a trigger phrase in the scenario points to one AWS service or practice.

## 5.1 Explain methods to secure AI systems

- **Shared responsibility model** applies unchanged to AI:
  - AWS secures the cloud: data centers, hardware, and the managed services that host models (Bedrock, SageMaker AI).
  - You secure what's in the cloud: your data, access to it, and service configuration.
  - The more managed the service, the more operational layers AWS handles, but access control, data protection, and configuration always stay with you. "Who encrypts the fine-tuning data?" → the customer.
- **IAM least privilege:**
  - Grant each component only the actions and data it needs (e.g. the app role can invoke one model and read one data store, nothing else).
  - Prefer **IAM roles**, which issue temporary credentials, over IAM users with long-lived access keys. Never grant broad admin access.
  - Cue: "give an AI application secure access to a data source" → a scoped IAM role.
- **Encryption:**
  - At rest: training data in S3, model artifacts, vector stores, logs. Keys managed in **AWS KMS**; use a customer managed key when you need control over rotation and access.
  - In transit: prompts and responses moving over the network, protected by **TLS**.
  - Trap: an answer covering only one state is incomplete.

| Scenario                                                             | Service or control                |
| -------------------------------------------------------------------- | --------------------------------- |
| Find PII or other sensitive data in S3 before training               | Amazon Macie                      |
| Reach AI services from a VPC without crossing the public internet    | AWS PrivateLink                   |
| Filter unsafe output, block denied topics, redact PII in a GenAI app | Amazon Bedrock Guardrails         |
| Give an AI agent a managed identity and secure access to its tools   | Amazon Bedrock AgentCore Identity |
| Govern what an agent is allowed to do                                | Policy in AgentCore               |
| Document a model's training data, evaluation, and limits             | Amazon SageMaker Model Cards      |

- **Macie vs PrivateLink:** Macie protects the data before it's used; PrivateLink protects the connection while the system runs.
- **General security still applies:** application security, threat detection, vulnerability management, infrastructure protection.
- **AI-specific risks:**
  - Prompt injection: hidden instructions in input make the model ignore its original instructions (reveal data, produce harmful content).
  - Data leakage: the model exposes sensitive training data or another user's information.
  - Toxicity: harmful, offensive, or hateful output.
- **Layered defenses** (no single control is enough, because model behavior is probabilistic):
  - Treat all input as untrusted.
  - Output filtering and validation before a response reaches the user.
  - Data leakage prevention: keep sensitive data out of prompts and training sets, and limit what the model can reach.
  - Audit trail and logging of every prompt and response, for detection and investigation.
- **Documenting data origins:**
  - Source citation: record where training and reference data came from.
  - Data lineage: the path from raw source through transformations to the training set.
  - Data cataloging: an inventory of datasets with descriptions, owners, and locations.
- **Secure data engineering:** assess data quality, apply privacy-enhancing technologies (masking, anonymization), enforce data access control, protect data integrity against tampering or corruption.
- **Hallucination detection and grounding:**
  - RAG grounding: retrieve passages from a trusted knowledge base and have the model answer from them.
  - Output validation: check responses against rules or expected formats.
  - Confidence scoring: route low-confidence answers to review or a human.
- **End-to-end pattern for a GenAI support assistant:** Macie scan and KMS encryption on the S3 knowledge base → least-privilege IAM role → model reached through PrivateLink with TLS → RAG grounding on approved documents → Guardrails on output → every interaction logged.

📖 Full lesson: [Securing AI Systems on AWS: IAM, Encryption, Guardrails, and Grounding](https://www.savemycert.com/revision/aws-ai-practitioner/securing-ai-systems-aws/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

## 5.2 Recognize governance and compliance regulations for AI systems

- **Security vs governance:** security keeps the system safe; governance shows it is run according to policy and regulation, and can prove it.
- **The chain to remember:** regulation or policy → control (a config rule, encryption setting, retention policy) → evidence (config history, API logs, compliance reports). Governance runs this chain continuously.

| Service             | Governance question it answers                                                                          | Exam cue                                                |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| AWS Config          | Are resources configured as required, and have they stayed compliant over time?                         | "track configuration changes", "noncompliant resources" |
| AWS CloudTrail      | Who called which API, when, and from where?                                                             | "audit trail of API calls"                              |
| Amazon Inspector    | Do workloads (instances, container images) carry known software vulnerabilities or unintended exposure? | "scan for vulnerabilities"                              |
| AWS Audit Manager   | Can we collect evidence that we meet a framework (SOC 2, ISO 27001, PCI DSS, or custom)?                | "automate audit evidence"                               |
| AWS Artifact        | Where do we download AWS's own compliance reports and review agreements?                                | "download AWS's SOC or ISO report"                      |
| AWS Trusted Advisor | Where does the account drift from AWS best practices (security, cost, performance, fault tolerance)?    | "best-practice recommendations"                         |

- **Confusable pairs:**
  - Config records **state**; CloudTrail records **actions**. Config says a bucket became noncompliant; CloudTrail says which call changed it.
  - Audit Manager builds evidence about **your** environment; Artifact provides AWS's reports about **AWS's** environment (the AWS half of shared responsibility).
- **For a GenAI deployment:** Config can confirm training-data buckets stay encrypted and logging stays enabled; CloudTrail captures who invoked a model or changed permissions.
- **Data governance strategies:**
  - Data lifecycle: the stages data passes through, from creation and use to archive and deletion.
  - Retention: the required keep period before data is deleted, frequently dictated by regulation.
  - Residency: where data is stored and processed; pin it to compliant AWS Regions. Can govern prompts, responses, and training data.
  - Logging: recording what happens to data and systems.
  - Monitoring and observation: actively watching logs and metrics to catch misuse, problems, or drift early.
- **Governance processes:**
  - Written policies: which data may be used, who signs off a model for production, and what gets logged.
  - Review cadence and review strategies: scheduled re-evaluation as data and risks change.
  - Transparency standards: openness about where AI is used and how it reaches decisions.
  - Team training requirements: builders and operators understand the policies and their duties.
- **Generative AI Security Scoping Matrix:** an AWS framework that scopes GenAI security by how you use the model, ranging from using a public consumer app at one end to fine-tuning or training your own model at the other. Your security and governance responsibility grows as you move up. Know what it is for; you don't need every scope.
- **Regulated example:** a healthcare assistant keeps patient data in-country (residency), sets retention and lifecycle rules, reviews on a fixed cadence, uses the scoping matrix to size its responsibility, then relies on Config, CloudTrail, Audit Manager, and Artifact to show regulation → control → evidence.

📖 Full lesson: [AI Governance and Compliance on AWS: Config, CloudTrail, and Audit Manager](https://www.savemycert.com/revision/aws-ai-practitioner/ai-governance-compliance-aws/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

[← Back to the study guide](../README.md)
