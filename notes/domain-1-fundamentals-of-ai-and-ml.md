# Domain 1: Fundamentals of AI and ML (20%)

This domain covers the vocabulary of AI and machine learning, how to judge whether AI fits a business problem, and the stages a model passes through from raw data to production. Most questions are short scenarios that ask you to name the term, technique, service, or metric being described.

## 1.1 Explain basic AI concepts and terminologies

- **The nesting order:** deep learning is a subset of ML, ML is a subset of AI, and GenAI rests on deep learning. Agentic AI sits on top of GenAI: a generative model used as the reasoning engine, plus memory and tool calls so it can plan and act across several steps.

| Term          | Means                                                                                   | Exam cue                                 |
| ------------- | --------------------------------------------------------------------------------------- | ---------------------------------------- |
| AI            | Any technique that makes a machine mimic human intelligence, including hand-coded rules | "rules-based system" is AI but not ML    |
| ML            | Systems that learn patterns from data instead of following written rules                | "learns from historical examples"        |
| Deep learning | ML using neural networks with many stacked layers                                       | images, speech, large unstructured data  |
| Generative AI | Deep learning that produces new text, images, audio, or code                            | "draft", "create", "generate"            |
| Agentic AI    | GenAI that takes actions with tools and memory                                          | "books the meeting", "issues the refund" |

- **Algorithm vs model:** the algorithm is the learning procedure; the model is the trained artifact it produces. Recipe vs cake.
- **Training vs inferencing:** training fits the model to example data (compute-heavy, done occasionally). Inferencing runs the finished model on new input (paid for on every call). "Learning from labeled history" is training; "scoring a live request" is inferencing.
- **Neural network:** layers of weighted, connected nodes. Many hidden layers is what makes it "deep".
- **Computer vision** = images and video. **NLP** = human language (sentiment, entities, translation). Speech recognition turns audio into text and is usually grouped with NLP.
- **LLM:** a very large neural network trained on text to predict and generate language. It powers most GenAI text apps and agents.
- **Bias vs fairness:** bias is a systematic skew in outputs, often from unrepresentative data. Fairness is the goal of equitable treatment across groups. Bias is the problem, fairness the objective.
- **Fit:**
  - Overfitting: strong on training data, weak on new data (memorized, did not generalize).
  - Underfitting: weak on both (model too simple).
- **Learning types:**
  - Supervised: labeled data, learns input-to-answer mapping (spam filter, house price).
  - Unsupervised: unlabeled data, finds structure on its own (customer segments, anomaly detection).
  - Reinforcement: no dataset of answers; an agent acts in an environment and learns from rewards and penalties (games, robot navigation).
- **Two separate data axes:**
  - Format: structured (tabular rows and columns, time-series) vs unstructured (images, text, audio).
  - Answers: labeled (each example carries the correct output) vs unlabeled. Labeling usually needs people, so it is slow and costly.

| Inferencing type | Use it when                                                                 | Exam cue                              |
| ---------------- | --------------------------------------------------------------------------- | ------------------------------------- |
| Batch            | Large volume, no one waiting                                                | "score every customer overnight"      |
| Real-time        | One request needs an instant answer                                         | "approve the payment at checkout"     |
| Asynchronous     | Large payloads or long processing; request is queued                        | "process a large document or video"   |
| Serverless       | Intermittent or unpredictable traffic, no servers to manage, scales to zero | "spiky traffic", "don't pay for idle" |

- **Traps:**
  - Deep learning is inside ML, not beside it.
  - Structured/unstructured is about format; labeled/unlabeled is about answers. Don't mix the axes.
  - "Groups items with no labels" is unsupervised (clustering), not classification.

📖 Full lesson: [AI vs ML vs Deep Learning: Core AIF-C01 Concepts and Terminology](https://www.savemycert.com/revision/aws-ai-practitioner/ai-ml-concepts-terminology/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

## 1.2 Identify practical use cases for AI

- **Where AI/ML adds value:**
  - Assisting human decisions: the model ranks or flags, a person decides (e.g. surface the likeliest fraud cases for an analyst).
  - Scalability: consistent evaluation of millions of items, far beyond a human team.
  - Automation: repetitive, pattern-based work such as routing tickets or transcribing calls.
  - Cues: "analyze at scale", "patterns humans would miss", "personalize for each user", "reduce manual effort".
- **When AI/ML is the wrong tool** (heavily tested):
  - The task needs an exact, deterministic answer every time. ML gives probabilistic estimates, so tax calculation, a documented refund rule, or renewal dates belong in ordinary code.
  - Cost outweighs benefit: the problem is small or rare, or a simple rule already works.
  - Not enough relevant, representative data to learn from.

| You want to                                                | Technique      | Learning type |
| ---------------------------------------------------------- | -------------- | ------------- |
| Predict a number on a continuous scale (price, demand)     | Regression     | Supervised    |
| Assign an item to a known category (spam / not spam)       | Classification | Supervised    |
| Discover natural groups with no labels (customer segments) | Clustering     | Unsupervised  |

- **Application → capability:** images → computer vision; audio → speech recognition; "customers also bought" → recommendation system; unusual transactions → fraud detection; future values from history → forecasting; natural-language questions over documents → knowledge base / intelligent search; multi-step task completion with tools → agentic AI.

| Scenario                                      | AWS managed service |
| --------------------------------------------- | ------------------- |
| Convert calls or audio to text                | Amazon Transcribe   |
| Read text aloud in a natural voice            | Amazon Polly        |
| Translate content between languages           | Amazon Translate    |
| Sentiment, entities, key phrases, PII in text | Amazon Comprehend   |
| Build a chatbot or voice interface            | Amazon Lex          |
| Detect objects or faces in images and video   | Amazon Rekognition  |
| Pull text and data out of scanned forms       | Amazon Textract     |
| Natural-language search across documents      | Amazon Kendra       |
| Personalized product recommendations          | Amazon Personalize  |
| Build, train, and deploy your own model       | Amazon SageMaker AI |

- **Managed service vs SageMaker AI:** pre-trained services need no ML skills or training data but can't be changed. SageMaker AI gives full control over a model trained on your data, at the cost of needing data and expertise. If a ready-made service already does the job, use it.
- **Traditional ML vs foundation model:**
  - Explainability required, strict regulation (credit, healthcare), or tight cost/latency → traditional ML (smaller, cheaper, easier to interpret and audit).
  - Generating text, images, or code, or broad flexible language tasks → foundation model.
- **Trap:** the biggest, newest model is not automatically correct. Look for the stated constraint.

📖 Full lesson: [Practical AI Use Cases and the AWS AI Service Catalog (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/ai-ml-use-cases-aws-services/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

## 1.3 Describe the AI/ML development lifecycle

| Stage                 | What happens                                 | AWS fit                                                                                                     |
| --------------------- | -------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Data collection       | Gather raw data into a central store         | Amazon S3 (data lake)                                                                                       |
| Data preparation      | Clean, dedupe, label, engineer features      | SageMaker Data Wrangler (prep), SageMaker Ground Truth (labeling), SageMaker Feature Store (reuse features) |
| Training              | Algorithm learns patterns from prepared data | SageMaker AI                                                                                                |
| Evaluation and tuning | Score on held-back data, adjust settings     | SageMaker AI                                                                                                |
| Deployment            | Expose the model, usually behind an API      | SageMaker AI endpoints, or Amazon Bedrock for managed FMs                                                   |
| Monitoring            | Watch errors, latency, and falling accuracy  | SageMaker Model Monitor (drift)                                                                             |
| Retraining            | Refresh on newer data and redeploy           | (loops back to evaluation)                                                                                  |

- **It is a loop:** monitoring triggers retraining, and the refreshed model is evaluated and deployed again. Map a symptom (messy inputs, poor test scores, stale live model) to the stage that owns it.
- **Sources of a foundation model** (buy → build; control, cost, and effort all rise):
  1. A provider's managed FM called through an API (Amazon Bedrock).
  2. An open-source pre-trained model you download, optionally adapt, and host.
  3. A custom model you train on your own data.
- **Running in production:**
  - Managed API: provider hosts it; low operational overhead, fast start, less control, usage-based pricing.
  - Self-hosted API: you run the infrastructure; full control, customization, and data isolation, but you own scaling, patching, and availability.
  - SageMaker AI endpoints sit between the two.
- **Other named tools:** Amazon Q is an AI assistant that helps people at work and when building on AWS; Kiro is an agentic development environment for writing and shipping code. Neither is where you train a model.
- **MLOps concepts:** experiment tracking, automated repeatable pipelines, scalable systems, keeping technical debt visible, and production readiness (reliable, monitored, secure, safely updatable).
- **Drift:** live data slowly stops resembling the training data and accuracy falls. Monitoring detects it; retraining fixes it.
- **Model metrics** are built from true/false positives and negatives:

| Metric    | Question it answers                                 | Prioritize when                                              |
| --------- | --------------------------------------------------- | ------------------------------------------------------------ |
| Accuracy  | What share of all predictions were right?           | Classes are balanced and errors cost the same                |
| Precision | Of the items flagged, how many were truly positive? | False positives are expensive (spam filter hiding real mail) |
| Recall    | Of the true positives, how many were caught?        | Missing a case is dangerous (disease screening, fraud)       |
| F1 score  | One balanced blend of precision and recall          | Both error types hurt                                        |

- **Accuracy trap:** on rare-event data, a model that always predicts "not fraud" scores very high accuracy while catching nothing.
- **Business metrics:** cost per user (or per prediction), development cost, customer feedback, ROI. Model metrics say whether the model is good at the task; business metrics say whether it is worth running. Excellent recall with negative ROI is still a bad investment.

📖 Full lesson: [The AI/ML Development Lifecycle & MLOps: Pipeline, Models & Metrics](https://www.savemycert.com/revision/aws-ai-practitioner/ai-ml-development-lifecycle-mlops/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

[← Back to the study guide](../README.md)
