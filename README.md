# AIF-C01 Study Guide: AWS Certified AI Practitioner

A free, open study guide for the **AWS Certified AI Practitioner (AIF-C01)** exam: revision notes for every domain, side-by-side comparisons of commonly confused services, a glossary, 20 worked sample questions, and the official syllabus as a checklist with a full lesson for every topic.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/aws-ai-practitioner/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/aws-ai-practitioner/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide) are a one-time paid upgrade.

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [What is in this repo](#what-is-in-this-repo)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Fundamentals of AI and ML](#domain-1-fundamentals-of-ai-and-ml)
  - [Domain 2: Fundamentals of GenAI](#domain-2-fundamentals-of-genai)
  - [Domain 3: Applications of Foundation Models](#domain-3-applications-of-foundation-models)
  - [Domain 4: Guidelines for Responsible AI](#domain-4-guidelines-for-responsible-ai)
  - [Domain 5: Security, Compliance, and Governance for AI Solutions](#domain-5-security-compliance-and-governance-for-ai-solutions)
- [How to study for AIF-C01](#how-to-study-for-aif-c01)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | AIF-C01 |
| Level | Foundational |
| Questions | 65 |
| Time limit | 90 min |
| Passing score | 700 / 1000 |
| Format | Multiple choice & response |
| Exam fee | $100 |
| Valid for | 3 years |

Exam details change. Always confirm them in the official [AWS Certified AI Practitioner (AIF-C01) exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html) from Amazon Web Services.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Fundamentals of AI and ML](#domain-1-fundamentals-of-ai-and-ml) | 20% | 3 |
| 2 | [Fundamentals of GenAI](#domain-2-fundamentals-of-genai) | 24% | 3 |
| 3 | [Applications of Foundation Models](#domain-3-applications-of-foundation-models) | 28% | 4 |
| 4 | [Guidelines for Responsible AI](#domain-4-guidelines-for-responsible-ai) | 14% | 2 |
| 5 | [Security, Compliance, and Governance for AI Solutions](#domain-5-security-compliance-and-governance-for-ai-solutions) | 14% | 2 |

That is 5 domains and 14 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

## What is in this repo

| File | What it gives you |
|---|---|
| [Domain 1 notes](notes/domain-1-fundamentals-of-ai-and-ml.md) | Fundamentals of AI and ML: condensed revision notes per topic |
| [Domain 2 notes](notes/domain-2-fundamentals-of-genai.md) | Fundamentals of GenAI: condensed revision notes per topic |
| [Domain 3 notes](notes/domain-3-applications-of-foundation-models.md) | Applications of Foundation Models: condensed revision notes per topic |
| [Domain 4 notes](notes/domain-4-guidelines-for-responsible-ai.md) | Guidelines for Responsible AI: condensed revision notes per topic |
| [Domain 5 notes](notes/domain-5-security-compliance-and-governance-for-ai-solutions.md) | Security, Compliance, and Governance for AI Solutions: condensed revision notes per topic |
| [Commonly confused services](comparisons.md) | Side-by-side tables of the services questions set against each other |
| [Glossary](glossary.md) | Every in-scope term and service in one sentence |
| [Sample questions](sample-questions.md) | 20 worked questions with answers and reasoning |
| [Exam-day guide](exam-day-guide.md) | Booking, testing options, scoring, results and retakes |

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Fundamentals of AI and ML

**Weight: 20%.** Core AI and ML concepts and terminology, practical use cases, and the AI/ML development lifecycle.

📝 Revision notes: [Domain 1: Fundamentals of AI and ML](notes/domain-1-fundamentals-of-ai-and-ml.md)

- [ ] **1.1 Explain basic AI concepts and terminologies**
  <br>Defining basic AI terms (AI, ML, deep learning, neural networks, computer vision, natural language processing [NLP], model, algorithm, training and inferencing, bias, fairness, fit, large language model [LLM], generative AI [GenAI], agentic AI); similarities and differences between AI, ML, GenAI, deep learning, and agentic AI; types of inferencing (batch, real-time, asynchronous, serverless); types of data in AI models (labeled and unlabeled, tabular, time-series, image, text, structured and unstructured); types of AI/ML learning (supervised, unsupervised, reinforcement learning methods).
  - 📖 Lesson: [AI vs ML vs Deep Learning: Core AIF-C01 Concepts and Terminology](https://www.savemycert.com/revision/aws-ai-practitioner/ai-ml-concepts-terminology/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
  - Must know: AI contains ML, ML contains deep learning, and generative AI is built on deep learning; agentic AI is GenAI that plans and acts using tools.
  - Must know: Predictive ML outputs a label or score for existing input; generative AI creates new content; generating one response is not agentic.
- [ ] **1.2 Identify practical use cases for AI**
  <br>Recognizing where AI/ML provides value (assisting human decision making, solution scalability, automation); when AI/ML solutions are not appropriate (cost-benefit analyses, when a specific outcome is needed instead of a prediction); selecting AI/ML techniques for use cases (regression, classification, clustering); real-world AI applications (computer vision, NLP, speech recognition, recommendation systems, fraud detection, forecasting, knowledge bases, agentic AI); capabilities of AWS managed AI/ML services (Amazon SageMaker AI, Amazon Transcribe, Amazon Translate, Amazon Comprehend, Amazon Lex, Amazon Polly); when traditional ML models or foundation models (FMs) fit a use case (regulatory concerns, explainability requirements, operational constraints).
  - 📖 Lesson: [Practical AI Use Cases and the AWS AI Service Catalog (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/ai-ml-use-cases-aws-services/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
  - Must know: AI/ML adds value when a task needs prediction or pattern-finding at scale, assists human decisions, or automates repetitive work.
  - Must know: AI/ML is the wrong tool when a guaranteed exact answer is required, when a simple rule already works, or when the cost and data needed outweigh the benefit; tabular data, a human reviewer, or a team without data scientists are not reasons to avoid it.
- [ ] **1.3 Describe the AI/ML development lifecycle**
  <br>Components of an AI/ML pipeline; sources of FM models (open source pre-trained models, training custom models); methods to use a model in production (managed API service, self-hosted API); relevant AWS services for each pipeline stage (Amazon Bedrock, Amazon Q, Amazon Quick, Kiro, SageMaker AI); fundamental MLOps concepts (experimentation, repeatable processes, scalable systems, managing technical debt, production readiness, model monitoring, model re-training); model performance metrics (accuracy, precision, recall, F1 score) and business metrics (cost per user, development costs, customer feedback, return on investment [ROI]).
  - 📖 Lesson: [The AI/ML Development Lifecycle & MLOps: Pipeline, Models & Metrics](https://www.savemycert.com/revision/aws-ai-practitioner/ai-ml-development-lifecycle-mlops/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
  - Must know: The AI/ML pipeline runs in order and loops: collect (and label) data, prepare it, train, evaluate and tune, deploy, monitor, then retrain — and a retrained model is evaluated before it is redeployed.
  - Must know: Three ways to source a foundation model: use a provider's managed FM (Amazon Bedrock), adapt an open-source pre-trained model, or train a custom model — moving from least to most control, cost, and effort.

### Domain 2: Fundamentals of GenAI

**Weight: 24%.** Generative AI concepts, its capabilities and limitations for business problems, and the AWS infrastructure for building GenAI applications.

📝 Revision notes: [Domain 2: Fundamentals of GenAI](notes/domain-2-fundamentals-of-genai.md)

- [ ] **2.1 Explain the basic concepts of generative AI (GenAI)**
  <br>Foundational GenAI concepts (tokens, chunking, embeddings, vectors, prompt engineering, transformer-based large language models [LLMs], foundation models [FMs], multi-modal models, diffusion models); potential GenAI use cases (image, video, and audio generation; summarization; AI assistants; translation; code generation; customer service agents; search; recommendation engines); the FM lifecycle (data selection, model selection, pre-training, fine-tuning, evaluation, deployment, feedback); the token-based pricing model and its effect on cost and performance for inference; the role of context engineering in FM applications; foundational agentic AI concepts (multi-agent system patterns, Model Context Protocol [MCP] and its role in connecting agents to external systems, multi-agent communication patterns, memory management, tool usage, workflow orchestration).
  - 📖 Lesson: [Generative AI Concepts: Tokens, Embeddings, and Foundation Models (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/generative-ai-concepts-tokens-embeddings/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
  - Must know: Generative AI creates new content; a foundation model (FM) is the broadly pre-trained base, and an LLM is a foundation model specialized for text.
  - Must know: A token is the small unit of text a model reads and writes; the context window is counted in tokens, and a chat that resends its whole history grows each turn until it overflows that window.
- [ ] **2.2 Understand the capabilities and limitations of GenAI for solving business problems**
  <br>Advantages of GenAI (adaptability, responsiveness, conversational capabilities, ability to generate content); disadvantages of GenAI solutions (hallucinations, interpretability, inaccuracy, nondeterminism); factors when selecting GenAI models (model types, performance requirements, capabilities, constraints, compliance, cost, latency, model complexity); business value and metrics for GenAI applications (cross-domain performance, ROI, efficiency, conversion rate, average revenue per user, accuracy, customer lifetime value).
  - 📖 Lesson: [Generative AI Capabilities and Limitations for Business (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/generative-ai-capabilities-limitations/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
  - Must know: GenAI's core advantages are adaptability, responsiveness, conversational capability, and the ability to generate original content.
  - Must know: A hallucination is fabricated content stated confidently; a knowledge cutoff is once-true but outdated content, and model drift is performance that changes over time, unlike run-to-run nondeterminism.
- [ ] **2.3 Describe AWS infrastructure and technologies for building GenAI applications**
  <br>AWS services and features to develop GenAI applications (Amazon Bedrock, Amazon SageMaker AI, SageMaker JumpStart, Amazon Quick, Kiro, Strands Agents, Amazon Bedrock AgentCore); advantages of AWS GenAI services (accessibility, lower barrier to entry, efficiency, cost-effectiveness, speed to market, ability to meet business objectives); benefits of AWS infrastructure for GenAI applications (security, compliance, responsibility, safety); cost tradeoffs of AWS GenAI services (responsiveness, availability, redundancy, performance, regional coverage, token-based pricing, provision throughput, custom models).
  - 📖 Lesson: [AWS Infrastructure and Services for Building GenAI Applications](https://www.savemycert.com/revision/aws-ai-practitioner/aws-genai-services-bedrock-sagemaker/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
  - Must know: Amazon Bedrock is a fully managed, serverless service for accessing foundation models from multiple providers through one API; with the Converse API, switching models is a model-ID change.
  - Must know: Amazon SageMaker AI builds, trains (including from scratch), fine-tunes and hosts models on instances you choose; SageMaker JumpStart starts you from pre-trained models deployed to your own SageMaker endpoints.

### Domain 3: Applications of Foundation Models

**Weight: 28%.** Design considerations for FM-based applications, prompt engineering, training and fine-tuning, and evaluating FM performance — the heaviest-weighted domain.

📝 Revision notes: [Domain 3: Applications of Foundation Models](notes/domain-3-applications-of-foundation-models.md)

- [ ] **3.1 Describe design considerations for applications that use foundation models (FMs)**
  <br>Selection criteria for FMs (cost, modality, latency, multi-lingual, model size, model complexity, customization, input/output length, prompt caching); the effect of inference parameters on model responses (temperature, input/output length); Retrieval Augmented Generation (RAG) and its business applications (Amazon Bedrock Knowledge Bases); AWS services for storing embeddings within vector databases (Amazon OpenSearch Service, Amazon Aurora, Amazon Neptune, Amazon RDS for PostgreSQL); cost tradeoffs of FM customization approaches (pre-training, fine-tuning, in-context learning, RAG, model distillation); the role of AI agents and their business applications.
  - 📖 Lesson: [Foundation Model Design: Selection, RAG, and Customization (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/foundation-model-design-rag-customization/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
  - Must know: Select a foundation model by first checking hard limits (modality, language support, context window), then trading off cost, latency, and model size and complexity.
  - Must know: The context window limits what one request can hold (prompt plus output); input that exceeds it is rejected, while the maximum output tokens setting truncates replies and bounds output cost.
- [ ] **3.2 Choose effective prompt engineering techniques**
  <br>Concepts and constructs of prompt engineering (context, instruction, negative prompts); prompt engineering techniques (chain-of-thought, zero-shot, single-shot, few-shot, prompt templates); benefits and best practices (response quality improvement, experimentation, guardrails, discovery, specificity and concision, using multiple comments); potential risks and limitations (exposure, poisoning, hijacking, jailbreaking); prompt versioning and management strategies with Amazon Bedrock Prompt Management.
  - 📖 Lesson: [Prompt Engineering Techniques: Zero-Shot to Chain-of-Thought (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/prompt-engineering-techniques-aif/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
  - Must know: Prompt engineering shapes a model's output by improving the prompt, with no training, making it the cheapest way to change model behavior.
  - Must know: The core prompt constructs are instruction (the task), context (background), input data, examples, and negative prompts; describing a situation only implies a rule, while a negative prompt excludes unwanted content explicitly.
- [ ] **3.3 Describe the training and fine-tuning process for FMs**
  <br>Key elements of training an FM (pre-training, fine-tuning, continuous pre-training, distillation); methods for fine-tuning an FM (instruction tuning, adapting models for specific domains, transfer learning, continuous pre-training); preparing data to fine-tune an FM (data curation, governance, size, labeling, representativeness, reinforcement learning from human feedback [RLHF]).
  - 📖 Lesson: [Training and Fine-Tuning Foundation Models](https://www.savemycert.com/revision/aws-ai-practitioner/foundation-model-training-fine-tuning/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
  - Must know: Pre-training builds broad knowledge from scratch on massive unlabeled text and is the most expensive step; you usually consume a provider's pre-trained model.
  - Must know: Pre-training and continuous (continued) pre-training are self-supervised: the text supplies its own next-token labels, so they need no labeled data.
- [ ] **3.4 Describe methods to evaluate FM performance**
  <br>Approaches to evaluate FM performance (human-in-the-loop evaluation, benchmark datasets, Amazon Bedrock Model Evaluation); relevant metrics (Recall-Oriented Understudy for Gisting Evaluation [ROUGE], Bilingual Evaluation Understudy [BLEU], BERTScore, LLM-as-a-judge); whether an FM effectively meets business objectives (productivity, user engagement, task engineering); evaluating the performance of applications built with FMs (RAG, agents, workflows); business objective alignment metrics for AI applications (task completion rate, user satisfaction, cost per interaction).
  - 📖 Lesson: [Evaluating Foundation Model Performance](https://www.savemycert.com/revision/aws-ai-practitioner/evaluating-foundation-model-performance/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
  - Must know: Human evaluation suits subjective quality but is slow and costly; benchmark datasets give fair, repeatable comparison but may not reflect your own data; Amazon Bedrock Model Evaluation runs evaluations as managed jobs.
  - Must know: Bedrock automatic jobs use built-in metrics (accuracy, robustness, toxicity) on built-in or your own datasets for one model; human jobs need your own prompt dataset and can compare up to two models; judge-model and RAG jobs score with an LLM.

### Domain 4: Guidelines for Responsible AI

**Weight: 14%.** Responsible development of AI systems, and the importance of transparent and explainable models.

📝 Revision notes: [Domain 4: Guidelines for Responsible AI](notes/domain-4-guidelines-for-responsible-ai.md)

- [ ] **4.1 Explain the development of AI systems that are responsible**
  <br>Features of responsible AI (bias, fairness, inclusivity, robustness, safety, veracity); tools to identify them (Amazon Bedrock Guardrails); responsible practices to select a model (environmental considerations, sustainability); legal risks of working with GenAI (intellectual property infringement claims, biased model outputs, loss of customer trust, end user risk, hallucinations); characteristics of datasets (inclusivity, diversity, curated data sources, balanced datasets); effects of bias and variance (effects on demographic groups, inaccuracy, overfitting, underfitting); tools to detect and monitor bias, trustworthiness, and truthfulness (analyzing label quality, human audits, subgroup analysis).
  - 📖 Lesson: [Responsible AI: Bias, Fairness, and Amazon Bedrock Guardrails](https://www.savemycert.com/revision/aws-ai-practitioner/responsible-ai-bias-fairness-guardrails/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
  - Must know: The features of responsible AI are bias, fairness, inclusivity, robustness, safety, and veracity — bias is the flaw, fairness the goal, and veracity (truthfulness) the feature generative AI most threatens.
  - Must know: Amazon Bedrock Guardrails is the managed safety layer for generative AI: content filters (strength set separately for prompts and responses, including prompt-attack detection), denied topics, word filters (fixed lists), sensitive information filters (mask or block PII and custom regex patterns), and contextual grounding checks.
- [ ] **4.2 Recognize the importance of transparent and explainable models**
  <br>Differences between models that are transparent and explainable and models that are not; tools to identify transparent and explainable models (Amazon SageMaker Model Cards, SageMaker Clarify, Amazon Bedrock Model Evaluations, open source models, data, licensing); tradeoffs between model safety and transparency (measuring interpretability and performance); principles of human-centered design for explainable AI (user-feedback mechanisms, AI decision transparency).
  - 📖 Lesson: [Transparent and Explainable AI Models: Model Cards and Tradeoffs](https://www.savemycert.com/revision/aws-ai-practitioner/transparent-explainable-ai-models/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
  - Must know: Transparency is understanding how a model works and was built; explainability is understanding why it produced a specific output. A model card gives the first, not the second.
  - Must know: Single decision trees and linear or logistic regression are interpretable; deep neural networks, LLMs and large tree ensembles are effectively black boxes, and an LLM's explanation of itself is generated text, not a trace.

### Domain 5: Security, Compliance, and Governance for AI Solutions

**Weight: 14%.** Securing AI systems on AWS, and the governance and compliance regulations that apply to them.

📝 Revision notes: [Domain 5: Security, Compliance, and Governance for AI Solutions](notes/domain-5-security-compliance-and-governance-for-ai-solutions.md)

- [ ] **5.1 Explain methods to secure AI systems**
  <br>AWS services and features to secure AI systems (IAM roles, policies, and permissions; encryption; Amazon Macie; AWS PrivateLink; the AWS shared responsibility model; Amazon Bedrock AgentCore Identity; Policy in AgentCore; Amazon Bedrock Guardrails); source citation and documenting data origins (data lineage, data cataloging, Amazon SageMaker Model Cards); best practices for secure data engineering (assessing data quality, privacy-enhancing technologies, data access control, data integrity); security and privacy considerations for AI systems (application security, threat detection, vulnerability management, infrastructure protection, prompt injection, encryption at rest and in transit, data leakage prevention, output filtering and validation, audit trail and logging requirements for AI interactions, toxicity); hallucination detection methods and grounding techniques (Retrieval Augmented Generation [RAG] grounding, output validation, confidence scoring).
  - 📖 Lesson: [Securing AI Systems on AWS: IAM, Encryption, Guardrails, and Grounding](https://www.savemycert.com/revision/aws-ai-practitioner/securing-ai-systems-aws/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
  - Must know: Under the AWS shared responsibility model, AWS secures the cloud infrastructure while you secure your data, access and configuration — that split does not change for AI workloads.
  - Must know: Use IAM roles with least privilege so each AI component gets only the permissions it needs and receives temporary credentials instead of long-lived keys.
- [ ] **5.2 Recognize governance and compliance regulations for AI systems**
  <br>AWS services and features for governance and regulation compliance (AWS Config, Amazon Inspector, AWS Artifact, AWS CloudTrail, AWS Trusted Advisor); data governance strategies (data lifecycles, logging, residency, monitoring, observation, retention); processes to follow governance protocols (policies, review cadence, review strategies, governance frameworks such as the Generative AI Security Scoping Matrix, transparency standards, team training requirements).
  - 📖 Lesson: [AI Governance and Compliance on AWS: Config, CloudTrail, and Audit Manager](https://www.savemycert.com/revision/aws-ai-practitioner/ai-governance-compliance-aws/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
  - Must know: Governance and compliance prove an AI system is run responsibly and meets the rules — think of the chain regulation to control to evidence, run continuously.
  - Must know: AWS Config tracks resource configuration and compliance over time (and conformance packs deploy a framework's rule set in one step); AWS CloudTrail records who called which API and when, including Amazon Bedrock model invocations.

## How to study for AIF-C01

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [AIF-C01 revision notes](https://www.savemycert.com/revision/aws-ai-practitioner/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide), free with an account.
2. **Practice straight after reading.** Answer [AIF-C01 practice questions](https://www.savemycert.com/practice/aws-ai-practitioner/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [AIF-C01 mock exam](https://www.savemycert.com/mocks/aws-ai-practitioner/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [AIF-C01 cheat sheet](https://www.savemycert.com/cheat-sheet/aws-ai-practitioner/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked AIF-C01 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [AWS Certified AI Practitioner (AIF-C01) exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html): the official source (Amazon Web Services)
- [AIF-C01 certification overview](https://www.savemycert.com/certifications/aws-ai-practitioner/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)
- [AIF-C01 revision notes](https://www.savemycert.com/revision/aws-ai-practitioner/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide): every lesson, free with an account
- [AIF-C01 practice questions](https://www.savemycert.com/practice/aws-ai-practitioner/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide): with an explanation on every option
- [AIF-C01 mock exams](https://www.savemycert.com/mocks/aws-ai-practitioner/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [AIF-C01 cheat sheet](https://www.savemycert.com/cheat-sheet/aws-ai-practitioner/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Amazon Web Services. AWS Certified AI Practitioner and AIF-C01 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
