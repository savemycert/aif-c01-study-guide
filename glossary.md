# AIF-C01 Glossary

184 AIF-C01 terms and services, each in one plain-English sentence.

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [Z](#z)

## A

- **Agentic AI**: A system that uses a generative model to reason, then plans and takes multi-step actions using tools and memory.
- **AI agent**: A system that uses a foundation model to reason and can call tools to take actions toward a goal.
- **Algorithm**: The learning procedure that is run over data to produce a model.
- **Amazon Augmented AI (Amazon A2I)**: An AWS service that sends low-confidence or sensitive predictions to human reviewers.
- **Amazon Bedrock**: A fully managed, serverless AWS service for using foundation models from several providers through one API.
- **Amazon Bedrock AgentCore**: A set of AWS services that provide the runtime and infrastructure to deploy and operate agents securely at scale.
- **Amazon Bedrock AgentCore Identity**: A capability that manages an AI agent's identity and secures its access to tools and resources.
- **Amazon Bedrock Agents**: A Bedrock feature that lets a model complete multi-step work by invoking APIs and tools.
- **Amazon Bedrock Guardrails**: A configurable safety layer that Bedrock applies to prompts and responses in generative AI applications.
- **Amazon Bedrock Knowledge Bases**: A Bedrock feature that connects a model to your own data for retrieval augmented generation.
- **Amazon Bedrock Model Evaluation**: A managed Bedrock capability that runs automatic and human evaluations to compare foundation models.
- **Amazon Bedrock Prompt Management**: A Bedrock capability for creating, storing, versioning, and reusing prompts.
- **Amazon Comprehend**: An AWS NLP service that finds sentiment, entities, key phrases, and PII in text.
- **Amazon Inspector**: An AWS service that continually scans workloads for software vulnerabilities and unintended exposure.
- **Amazon Lex**: An AWS service for building chatbots and voice interfaces.
- **Amazon Macie**: An AWS service that uses machine learning to discover sensitive data, such as PII, in Amazon S3.
- **Amazon OpenSearch Service**: A search and analytics service with vector search, commonly used to store embeddings for RAG.
- **Amazon Polly**: An AWS service that converts text to lifelike speech.
- **Amazon Q**: An AWS generative AI assistant, offered as Q Business for employees and Q Developer for software teams.
- **Amazon SageMaker AI**: The AWS service for building, training, and deploying your own ML models.
- **Amazon SageMaker Clarify**: An AWS tool that detects bias in data and models and explains predictions through feature attribution.
- **Amazon SageMaker JumpStart**: A hub inside SageMaker AI for deploying and fine-tuning pre-trained models and solutions.
- **Amazon SageMaker Model Cards**: A way to document a model's intended use, training data, performance, and limitations in one place.
- **Amazon SageMaker Model Monitor**: An AWS tool that watches deployed models for data and quality drift.
- **Amazon Transcribe**: An AWS service that converts speech to text.
- **Artificial intelligence (AI)**: The broad field of making machines perform tasks that normally require human intelligence, including rules-based systems.
- **Asynchronous inferencing**: Queuing large or slow requests and returning results when processing finishes.
- **Attention mechanism**: The part of a transformer that weighs how strongly each token relates to the others.
- **Audit trail**: A log of AI interactions and account activity kept for detection, investigation, and proof.
- **AWS Artifact**: A self-service portal for downloading AWS's compliance reports and reviewing agreements.
- **AWS Audit Manager**: An AWS service that collects evidence about your AWS usage and maps it to compliance framework controls.
- **AWS CloudTrail**: An AWS service that records API calls and account activity as an audit trail.
- **AWS Config**: An AWS service that records resource configurations over time and evaluates them against rules.
- **AWS Identity and Access Management (IAM)**: The AWS service that controls who can perform which actions on which resources.
- **AWS Key Management Service (AWS KMS)**: The AWS service that creates and manages encryption keys.
- **AWS PrivateLink**: Private connectivity from a VPC to AWS services that keeps traffic off the public internet.
- **AWS Trusted Advisor**: An AWS service that checks an account against best practices for security, cost, performance, and fault tolerance.

## B

- **Balanced dataset**: Training data with comparable representation across the groups a model will serve.
- **Batch inferencing**: Scoring a large volume of data at once when no immediate answer is needed.
- **Benchmark dataset**: A standardized test set with expected answers used to compare models consistently.
- **BERTScore**: A metric that compares the meaning of generated and reference text using embeddings.
- **Bias (fairness sense)**: A systematic skew in a model's outputs that treats some groups unfairly.
- **Bias (statistical sense)**: Error from a model too simple to capture the real pattern, which leads to underfitting.
- **Black-box model**: A model whose internal reasoning people cannot trace, such as a deep neural network or LLM.
- **Black-box problem**: The pattern in which the most accurate models are often the hardest to explain.
- **BLEU**: A metric that scores machine translation by its closeness to reference translations.

## C

- **Chain-of-thought prompting**: Asking a model to reason through intermediate steps before giving its answer.
- **Chunking**: Splitting a large document into smaller sections so an application can store and retrieve the relevant parts.
- **Classification**: A supervised technique that assigns an item to one of a fixed set of categories.
- **Clustering**: An unsupervised technique that groups similar items without predefined labels.
- **Compliance**: Meeting the requirements of applicable regulations, standards, and internal policies.
- **Computer vision**: The field of AI that interprets images and video.
- **Confidence scoring**: Rating how sure a system is of an answer so low-confidence responses can be reviewed.
- **Content filter**: A Guardrails policy, with adjustable strength, that blocks harmful categories like hate, violence, insults, misconduct, and sexual content.
- **Context engineering**: Deciding what information a model gets, how much of it, and when, so answers are accurate without wasting tokens.
- **Context window**: The maximum number of tokens a model can consider in one call, covering both input and output.
- **Contextual grounding check**: A Guardrails policy that flags responses not supported by the supplied source material.
- **Continuous pre-training**: Continuing to train an existing model on unlabeled domain data to deepen its knowledge.
- **Conversion rate**: The share of users who complete a desired action, such as a purchase.
- **Cost per interaction**: The average cost of serving one request to an AI application.
- **Curated data source**: Data that has been deliberately selected and cleaned for quality and relevance.
- **Customer lifetime value**: The total revenue a business expects from a customer over the whole relationship.
- **Customer managed key**: A KMS key you control, including its rotation and access policy.

## D

- **Data cataloging**: Maintaining an inventory of datasets with descriptions, owners, and locations.
- **Data integrity**: Assurance that data has not been tampered with or corrupted.
- **Data leakage**: A model exposing sensitive information from its training data or another user's session.
- **Data lifecycle**: The stages data passes through, from creation and use to archiving and deletion.
- **Data lineage**: The recorded path of data from its original source through each transformation to its final use.
- **Data residency**: The requirement that data be stored and processed in a particular country or region.
- **Data retention**: The rule setting how long data must be kept, after which it is deleted.
- **Deep learning**: Machine learning that uses neural networks with many stacked layers.
- **Denied topic**: A Guardrails policy that defines a subject the application must refuse to discuss.
- **Diffusion model**: A generative model, mainly for images, that turns random noise into a picture step by step.
- **Domain adaptation**: Fine-tuning that specializes a general model for a field such as law, medicine, or finance.
- **Drift**: The gradual divergence of live data from training data, which lowers a model's accuracy.

## E

- **Embedding**: A numeric representation of the meaning of a piece of content, where similar meanings get similar numbers.
- **Encryption at rest**: Protecting stored data so it is unreadable without the key.
- **Encryption in transit**: Protecting data as it moves across a network, typically with TLS.
- **Explainability**: Understanding why a model produced a specific output.

## F

- **F1 score**: A single metric that balances precision and recall.
- **Fairness**: The goal of a model treating individuals and groups equitably.
- **Feature attribution**: An explainability method that shows how much each input contributed to a prediction.
- **Few-shot prompting**: Giving a model several examples before the task so it can follow the pattern.
- **Fine-tuning**: Further training a pre-trained model on narrower data to specialize it.
- **FM lifecycle**: The ordered stages a foundation model moves through, from choosing data and a model, through pre-training and fine-tuning, to evaluation, deployment, and feedback.
- **Foundation model (FM)**: A large, general-purpose model trained on wide-ranging data and reusable across many tasks.

## G

- **Generative AI (GenAI)**: Deep learning models that produce new content such as text, images, audio, or code.
- **Generative AI Security Scoping Matrix**: An AWS framework that sets the security scope of a generative AI workload by how the model is used.
- **Governance**: The policies, processes, and evidence that show an AI system is run according to rules and regulations.
- **Grounding**: Tying a model's answer to supplied source material instead of its training alone.

## H

- **Hallucination**: Output that is false or fabricated but presented with confidence.
- **Human audit**: A review by people of a model's behavior and outputs for fairness and safety.
- **Human evaluation**: Having people rate or compare model outputs on criteria such as helpfulness and tone.
- **Human-centered design**: Designing AI so people are told when it is used, can give feedback, and can contest its decisions.

## I

- **IAM role**: An identity that applications and services assume to receive temporary credentials.
- **In-context learning**: Guiding a model with instructions and examples inside the prompt, with no training.
- **Inclusivity**: Making sure an AI system serves people of all kinds well, underrepresented groups included.
- **Inference parameters**: Settings that shape each response a model generates without changing the model itself.
- **Inferencing**: Running a trained model on new, unseen input to get a prediction or output.
- **Instruction**: The part of a prompt that states the task to perform.
- **Instruction tuning**: Fine-tuning that improves a model's ability to follow instructions across many tasks.
- **Intellectual-property infringement**: A legal risk in which a model reproduces copyrighted material from its training data.
- **Interpretability**: How well a person can understand why a model produced a particular output.
- **Interpretable model**: A model simple enough for a person to follow its reasoning, such as a decision tree or linear regression.

## J

- **Jailbreaking**: Crafting input to get around a model's safety rules.

## K

- **Kiro**: An agentic development environment that helps engineers plan and build software with AI.

## L

- **Label quality analysis**: Checking that training labels are accurate and consistent.
- **Labeled data**: Data in which each example carries the correct answer.
- **Large language model (LLM)**: A very large neural network trained on text to predict and generate language.
- **Least privilege**: Granting each user or component only the permissions it needs and nothing more.
- **LLM-as-a-judge**: Using a capable model to grade another model's outputs against defined criteria.

## M

- **Machine learning (ML)**: The part of AI in which systems learn patterns from data rather than following hand-written rules.
- **Max tokens**: An inference parameter that caps how long a generated response can be.
- **Memory management**: How an agent keeps relevant information across steps or conversations.
- **MLOps**: Practices that make ML work repeatable, automated, scalable, and production-ready.
- **Model**: The trained artifact that stores learned patterns and makes predictions on new input.
- **Model Context Protocol (MCP)**: A standard interface for connecting AI agents to external systems and data sources.
- **Model distillation**: Training a smaller student model to reproduce the behavior of a larger teacher model.
- **Multi-agent system**: A design in which several specialized agents cooperate on parts of a larger problem.
- **Multi-modal model**: A model that accepts or produces more than one type of data, such as text and images.

## N

- **Natural language processing (NLP)**: The field of AI that understands and works with human language.
- **Negative prompt**: The part of a prompt that tells the model what to avoid.
- **Neural network**: A model made of layers of connected, weighted nodes that pass signals forward and learn complex relationships.
- **Nondeterminism**: The tendency of a generative model to return different answers to the same prompt.

## O

- **On-demand pricing**: Pay-per-token model inference with no commitment.
- **Output filtering and validation**: Checking a model's response against safety rules and expected formats before it reaches the user.
- **Overfitting**: When a model learns its training data too closely and performs poorly on new data.

## P

- **Performance-interpretability tradeoff**: The tension between making a model more accurate and making it easier to understand.
- **Personally identifiable information (PII)**: Data that can identify a person, such as a name, email address, or account number.
- **pgvector**: A PostgreSQL extension that stores and searches vectors, usable in Amazon RDS for PostgreSQL and Aurora.
- **Policy in AgentCore**: Controls that govern what an AI agent running on AgentCore is allowed to do.
- **Pre-training**: The costly first training stage in which a model learns broad patterns from a very large dataset.
- **Precision**: The share of a model's positive predictions that were actually positive.
- **Privacy-enhancing technologies**: Techniques such as masking and anonymization that protect personal data.
- **Prompt caching**: Reusing repeated prompt content across calls to lower cost and latency.
- **Prompt engineering**: Designing a model's input so it returns accurate, relevant, useful output.
- **Prompt injection**: An attack that hides instructions in a model's input so it abandons its original instructions.
- **Prompt poisoning**: Tampering with the examples, context, or data a model depends on so its output can no longer be trusted.
- **Prompt template**: A reusable prompt with placeholders that are filled in for each request.
- **Provisioned Throughput**: Reserved model capacity billed hourly, suited to steady, high-volume traffic.

## R

- **Real-time inferencing**: Returning a prediction immediately for a single request.
- **Recall**: The share of actual positives that a model correctly identified.
- **Regression**: A supervised technique that predicts a continuous numeric value.
- **Reinforcement learning**: Learning by trial and error, where an agent earns rewards or penalties for its actions.
- **Reinforcement learning from human feedback (RLHF)**: Aligning a model with human preferences by training a reward model on people's rankings of its outputs.
- **Responsible AI**: Designing, building, and running AI systems so they are fair, safe, transparent, and trustworthy.
- **Retrieval Augmented Generation (RAG)**: Retrieving relevant passages from a knowledge source and adding them to the prompt so the model answers from them.
- **Review cadence**: The fixed schedule on which AI systems and their policies are re-evaluated.
- **Reward model**: A model trained on human preference rankings that scores outputs during RLHF.
- **Robustness**: A model's ability to keep performing reliably on noisy, unexpected, or adversarial input.
- **ROUGE**: A metric that scores a generated summary by its overlap with a reference summary.

## S

- **Safety**: Keeping an AI system from producing harmful, dangerous, or offensive output.
- **Semantic search**: Search that matches on meaning by comparing embeddings rather than exact keywords.
- **Sensitive information filter**: A Guardrails policy that detects PII and redacts or blocks it.
- **Serverless inferencing**: Running inference with no servers to manage, scaling automatically with demand.
- **Shared responsibility model**: The split in which AWS secures the cloud infrastructure and the customer secures their data, access, and configuration.
- **Single-shot prompting**: Giving a model exactly one example before the task, also called one-shot.
- **Strands Agents**: An open-source AWS toolkit for writing AI agents in code.
- **Structured data**: Data in a predictable format such as rows and columns, including tabular and time-series data.
- **Subgroup analysis**: Measuring a model's performance separately for each demographic group to find where it underperforms.
- **Supervised learning**: Learning from labeled examples to predict the correct answer for new inputs.
- **Sustainability (model selection)**: Choosing right-sized and reused models to limit the energy and environmental cost of AI.

## T

- **Task completion rate**: How often an AI application successfully finishes what the user asked for.
- **Temperature**: An inference parameter that controls randomness; lower values give more consistent output and higher values more varied output.
- **Token**: The small unit of text, such as a word piece or punctuation mark, that a language model reads and generates.
- **Token-based pricing**: Billing based on the number of input and output tokens rather than the number of requests.
- **Tool usage**: An agent's ability to call external functions or APIs to fetch data or perform actions.
- **Top-k**: An inference parameter that limits sampling to the k most likely next tokens.
- **Top-p**: An inference parameter that limits sampling to the smallest set of tokens whose combined probability reaches p.
- **Toxicity**: Harmful, offensive, or hateful content produced by a model.
- **Training**: The phase in which an algorithm adjusts a model using example data.
- **Transfer learning**: Reusing what a model learned on one task as the starting point for another.
- **Transformer**: The neural network architecture behind modern LLMs, built around an attention mechanism.
- **Transparency**: Insight into a model's design, training data, performance, and limitations.

## U

- **Underfitting**: When a model is too simple to capture the real pattern and performs poorly even on training data.
- **Unstructured data**: Data with no fixed schema, such as images, free text, and audio.
- **Unsupervised learning**: Learning structure from unlabeled data, such as grouping similar items.
- **User-feedback mechanism**: A way for users to rate, correct, or challenge an AI output that feeds back into improving the system.

## V

- **Variance**: Error from a model too sensitive to its training data, which leads to overfitting.
- **Vector**: The ordered list of numbers that an embedding takes the form of.
- **Vector database**: A data store built to hold embeddings and quickly find the ones closest to a query.
- **Veracity**: The truthfulness of a model's output, meaning it is accurate and factually grounded.

## W

- **Workflow orchestration**: Coordinating and chaining the steps an agent or application takes to finish a multi-step task.

## Z

- **Zero-shot prompting**: Giving a model a task with no examples.

[← Back to the study guide](README.md)
