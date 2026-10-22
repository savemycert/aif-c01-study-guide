# AIF-C01 Commonly Confused Services and Concepts

Side-by-side comparisons of the AIF-C01 services and ideas that exam questions most often set against each other. Each table ends with the one thing to remember.

- [Domain 1: Fundamentals of AI and ML](#domain-1-fundamentals-of-ai-and-ml)
- [Domain 2: Fundamentals of GenAI](#domain-2-fundamentals-of-genai)
- [Domain 3: Applications of Foundation Models](#domain-3-applications-of-foundation-models)
- [Domain 4: Guidelines for Responsible AI](#domain-4-guidelines-for-responsible-ai)
- [Domain 5: Security, Compliance, and Governance for AI Solutions](#domain-5-security-compliance-and-governance-for-ai-solutions)

## Domain 1: Fundamentals of AI and ML

### AI vs ML vs Deep Learning vs Generative AI

|                      | AI                                                         | Machine learning                    | Deep learning                                 | Generative AI                                |
| -------------------- | ---------------------------------------------------------- | ----------------------------------- | --------------------------------------------- | -------------------------------------------- |
| What it is           | Any technique that lets a machine mimic human intelligence | AI that learns patterns from data   | ML built on many-layered neural networks      | Deep learning models that create new content |
| Relationship         | The outer circle                                           | Inside AI                           | Inside ML                                     | Built on deep learning                       |
| Needs data to learn? | Not always (rules-based systems count)                     | Yes                                 | Yes, usually a lot                            | Yes, very large datasets                     |
| Example              | A hand-coded tax calculator                                | A spam filter trained on past email | Recognizing objects in photos                 | Drafting an email from a prompt              |
| Exam cue             | "fixed rules", "mimics human reasoning"                    | "learns from historical examples"   | "neural network", "images or speech at scale" | "generate", "create", "draft"                |

**Remember:** each term sits inside the one to its left. A system that follows hand-written rules is AI but not ML, and agentic AI adds tools and memory on top of generative AI.

### Supervised vs Unsupervised vs Reinforcement Learning

|                    | Supervised                                | Unsupervised                            | Reinforcement                              |
| ------------------ | ----------------------------------------- | --------------------------------------- | ------------------------------------------ |
| Data               | Labeled: each example includes the answer | Unlabeled: no answers                   | No fixed dataset; an environment to act in |
| Learns by          | Mapping inputs to known outputs           | Finding structure and groups on its own | Trial and error with rewards and penalties |
| Typical techniques | Regression, classification                | Clustering, anomaly detection           | Agent policy learning                      |
| Example            | Spam detection, price prediction          | Customer segmentation                   | Game playing, robot navigation             |
| Exam cue           | "labeled data", "known outcomes"          | "no labels", "group similar items"      | "reward", "trial and error"                |

**Remember:** look for the word "labeled". Labeled means supervised, unlabeled means unsupervised, and rewards mean reinforcement.

### Regression vs Classification vs Clustering

|               | Regression                        | Classification                               | Clustering                           |
| ------------- | --------------------------------- | -------------------------------------------- | ------------------------------------ |
| Output        | A continuous number               | One of a fixed set of categories             | Groups discovered in the data        |
| Learning type | Supervised                        | Supervised                                   | Unsupervised                         |
| Needs labels? | Yes                               | Yes                                          | No                                   |
| Example       | Next month's sales, a house price | Spam or not spam, product type from an image | Customer segments by buying behavior |
| Exam cue      | "predict a value", "how much"     | "which category", "yes or no"                | "segment", "no predefined groups"    |

**Remember:** a number is regression, a known bucket is classification, and grouping without labels is clustering.

### Precision vs Recall vs F1 Score

|                     | Precision                                                     | Recall                                                       | F1 score                                                              |
| ------------------- | ------------------------------------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------------- |
| Question it answers | Of everything flagged positive, how much really was positive? | Of everything really positive, how much did the model catch? | How good is the balance between the two?                              |
| Hurt most by        | False positives                                               | False negatives                                              | Either error type                                                     |
| Prioritize when     | A false alarm is costly                                       | A miss is costly or dangerous                                | Both errors matter and you need one number                            |
| Example             | Spam filter that must not bury real email                     | Cancer screening, fraud detection                            | Tuning a fraud model that must catch fraud without blocking customers |
| Exam cue            | "minimize false positives"                                    | "catch every case", "minimize false negatives"               | "balance precision and recall"                                        |

**Remember:** precision protects against false alarms and recall protects against misses. On imbalanced data, accuracy alone can look excellent while the model catches nothing.

### Amazon Comprehend vs Amazon Textract vs Amazon Rekognition

|            | Amazon Comprehend                               | Amazon Textract                       | Amazon Rekognition                         |
| ---------- | ----------------------------------------------- | ------------------------------------- | ------------------------------------------ |
| What it is | NLP service for text                            | Document text and data extraction     | Image and video analysis (computer vision) |
| Input      | Text you already have                           | Scanned documents and forms           | Images and video                           |
| Output     | Sentiment, entities, key phrases, language, PII | The text and field values on the page | Detected objects, faces, and scenes        |
| Exam cue   | "analyze sentiment", "extract entities"         | "pull data from scanned forms"        | "detect objects or faces"                  |

**Remember:** Textract reads the page, Comprehend understands the words, and Rekognition looks at pictures. A scanned form often goes through Textract first, then Comprehend.

## Domain 2: Fundamentals of GenAI

### Amazon Bedrock vs Amazon SageMaker AI vs Amazon Q

|                  | Amazon Bedrock                                                                         | Amazon SageMaker AI                                           | Amazon Q                                                                       |
| ---------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| What it is       | Managed, serverless access to foundation models from several providers through one API | Platform to build, train, fine-tune, and host your own models | Generative AI assistant (Q Business for employees, Q Developer for developers) |
| Who uses it      | Developers adding GenAI features to an application                                     | Data scientists and ML engineers                              | End users and software teams                                                   |
| Control          | Low; AWS runs the infrastructure                                                       | High; you configure training, instances, and endpoints        | You use it; you don't build a model                                            |
| Expertise needed | Low                                                                                    | Higher (ML and operations skills)                             | None beyond using an assistant                                                 |
| Exam cue         | "access foundation models via one API", "no infrastructure"                            | "train a custom model", "full control"                        | "AI assistant for the business", "help developers with code"                   |

**Remember:** call a model with Bedrock, build a model with SageMaker AI, and give people an assistant with Amazon Q.

### On-Demand vs Provisioned Throughput (Amazon Bedrock)

|                           | On-demand                                         | Provisioned Throughput                            |
| ------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| Pricing                   | Pay per input and output token                    | Hourly rate for reserved model capacity           |
| Commitment                | None                                              | Reserved capacity                                 |
| Traffic pattern           | Variable, spiky, low-volume, experimental         | Steady, predictable, high-volume                  |
| Cost per request at scale | Higher                                            | Lower effective cost                              |
| Custom models             | Not available for some custom (fine-tuned) models | Required for some custom models                   |
| Exam cue                  | "unpredictable usage", "just experimenting"       | "consistent high volume", "guaranteed throughput" |

**Remember:** match the pricing model to the traffic. Unpredictable traffic points to on-demand, steady heavy traffic to Provisioned Throughput.

### Tokenization vs Chunking

|                    | Tokenization                                         | Chunking                                                                |
| ------------------ | ---------------------------------------------------- | ----------------------------------------------------------------------- |
| What it splits     | Text into tokens, the tiny units a model reads       | A large document into sections an application can manage                |
| Who does it        | The model's tokenizer                                | Your application or a managed RAG service                               |
| Size of the pieces | Word, part of a word, or punctuation                 | Typically a few paragraphs                                              |
| Why it matters     | Sets context-window use and token-based cost         | Makes long content searchable so only relevant parts go into the prompt |
| Exam cue           | "unit of text a model processes", "billed per token" | "split a 200-page manual", "prepare documents for retrieval"            |

**Remember:** tokens are how a model reads, and chunks are how an application stores and retrieves documents.

### LLM vs Multi-Modal Model vs Diffusion Model

|                  | Transformer-based LLM                                     | Multi-modal model                                   | Diffusion model                                       |
| ---------------- | --------------------------------------------------------- | --------------------------------------------------- | ----------------------------------------------------- |
| Works with       | Text                                                      | More than one data type (text, image, audio, video) | Mainly images                                         |
| How it generates | Predicts the next token, using attention to relate tokens | Combines inputs or outputs across data types        | Starts from random noise and refines it into an image |
| Example          | Drafting an answer or a summary                           | Answering a text question about a photo             | Producing a picture from a text description           |
| Exam cue         | "generate text", "transformer"                            | "image and text together"                           | "generate an image from a prompt"                     |

**Remember:** LLMs write, diffusion models paint from noise, and multi-modal models handle more than one kind of data.

### Hallucination vs Nondeterminism vs Limited Interpretability

|                    | Hallucination                                                  | Nondeterminism                                            | Limited interpretability                                                 |
| ------------------ | -------------------------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------ |
| What goes wrong    | The output is false or invented but sounds confident           | The same prompt gives different answers on different runs | Nobody can say why the model produced a given output                     |
| Why it happens     | The model generates plausible text rather than checking facts  | Generation samples from probabilities                     | Billions of parameters act as a black box                                |
| Business impact    | Legal, financial, and trust damage                             | Harder testing, QA, and reproducibility                   | Hard to justify decisions to regulators or customers                     |
| Typical mitigation | Grounding in verified sources, human review, output validation | Lower temperature, testing, validation                    | Simpler models or explainability tools where decisions must be justified |
| Exam cue           | "states false facts confidently"                               | "same prompt, different answers"                          | "cannot explain why"                                                     |

**Remember:** hallucination is about truth, nondeterminism is about consistency, and interpretability is about explanation.

## Domain 3: Applications of Foundation Models

### Prompt Engineering vs RAG vs Fine-Tuning

|                    | Prompt engineering                                             | RAG                                                                      | Fine-tuning                                                  |
| ------------------ | -------------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------ |
| What it is         | Rewriting the request with instructions, context, and examples | Retrieving relevant passages and adding them to the prompt at query time | Further training the model on your labeled examples          |
| Changes the model? | No                                                             | No                                                                       | Yes, it updates the weights                                  |
| Cost and effort    | Lowest                                                         | Low to moderate                                                          | Higher                                                       |
| Best for           | Quick guidance, formatting, tone for one request               | Answers from current or private documents that change often              | Consistent style, format, or task behavior on every call     |
| Weak spot          | Limited to what fits in the prompt and context window          | Only as good as the retrieval                                            | Needs quality labeled data; must be redone when needs change |
| AWS feature        | Amazon Bedrock Prompt Management                               | Amazon Bedrock Knowledge Bases                                           | Custom model training (e.g. SageMaker AI)                    |
| Exam cue           | "cheapest way to adapt", "no training"                         | "private or up-to-date data without retraining"                          | "adapt the model's behavior to our data"                     |

**Remember:** only fine-tuning changes the model. New facts point to RAG, new behavior points to fine-tuning, and try prompting first.

### Zero-Shot vs Few-Shot vs Chain-of-Thought Prompting

|             | Zero-shot                              | Few-shot                                                  | Chain-of-thought                                  |
| ----------- | -------------------------------------- | --------------------------------------------------------- | ------------------------------------------------- |
| What it is  | Instruction and input with no examples | Several worked input/output examples before the real task | A request to reason step by step before answering |
| Improves    | Speed and simplicity                   | Consistency of format and judgment                        | Accuracy on multi-step problems                   |
| Token cost  | Lowest                                 | Higher (the examples)                                     | Higher (the reasoning output)                     |
| Use it when | The task is simple and well understood | The pattern or labeling scheme isn't obvious              | Logic, math, or multi-part analysis               |
| Exam cue    | "no examples provided"                 | "include a few examples in the prompt"                    | "think step by step", "show reasoning"            |

**Remember:** zero-shot and few-shot are about how many examples you give, while chain-of-thought is about asking for the reasoning. Single-shot means exactly one example.

### Fine-Tuning vs Continuous Pre-Training vs Distillation

|          | Fine-tuning                                  | Continuous pre-training                                     | Distillation                                    |
| -------- | -------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------- |
| Goal     | Adapt behavior to a specific task or style   | Deepen a model's knowledge of a domain                      | Get a smaller, cheaper, faster model            |
| Data     | Labeled input/output pairs                   | Large amounts of unlabeled domain text                      | Outputs from a large teacher model              |
| Result   | Same model, new behavior                     | Same model, more domain knowledge                           | A new, smaller student model                    |
| Tradeoff | Needs quality labels; redo when needs change | Costs more than fine-tuning                                 | Some capability may be lost                     |
| Exam cue | "match our tone", "our ticket categories"    | "absorb medical or legal vocabulary", "no labeled examples" | "reduce inference cost", "mimic a larger model" |

**Remember:** fine-tuning teaches behavior, continuous pre-training adds knowledge, and distillation shrinks the model.

### ROUGE vs BLEU vs BERTScore vs LLM-as-a-Judge

|                         | ROUGE                            | BLEU                              | BERTScore                                | LLM-as-a-judge                           |
| ----------------------- | -------------------------------- | --------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Measures                | Overlap with a reference summary | Match with reference translations | Similarity of meaning, using embeddings  | A model's grade against criteria you set |
| Needs a reference text? | Yes                              | Yes                               | Yes                                      | Not necessarily                          |
| Task                    | Summarization                    | Machine translation               | Paraphrase and meaning-preserving output | Open-ended text at scale                 |
| Exam cue                | "evaluate summaries"             | "evaluate translations"           | "semantic similarity"                    | "use a model to grade another model"     |

**Remember:** ROUGE for summaries, BLEU for translations, BERTScore for meaning, and LLM-as-a-judge when you need human-style grading without the human cost.

### Prompt Injection vs Jailbreaking

|                        | Prompt injection                                                    | Jailbreaking                                                      |
| ---------------------- | ------------------------------------------------------------------- | ----------------------------------------------------------------- |
| What the attacker does | Hides instructions inside input the model processes                 | Writes input designed to get around the model's safety rules      |
| Goal                   | Make the model drop its original instructions and do something else | Get restricted or harmful content the model would normally refuse |
| Typical source         | Untrusted content such as a document, message, or fetched web page  | Input written to the model to test or evade its limits            |
| Exam cue               | "trick the model into ignoring its instructions"                    | "bypass safety rules"                                             |

**Remember:** injection overrides the app's instructions, and jailbreaking defeats the model's safety rules. Both work because the model treats everything in the prompt as text to act on.

## Domain 4: Guidelines for Responsible AI

### Bias vs Variance

|                           | High bias                                                   | High variance                                                            |
| ------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------ |
| What it is                | Error from a model too simple to capture the real pattern   | Error from a model too sensitive to its training data                    |
| Fit problem               | Underfitting                                                | Overfitting                                                              |
| Training data performance | Poor                                                        | Strong                                                                   |
| New data performance      | Poor                                                        | Poor                                                                     |
| Fairness angle            | May default to the majority outcome, failing smaller groups | May learn quirks of the dominant group (e.g. one accent) and fail others |
| Exam cue                  | "poor on both training and test data"                       | "great in training, poor in production"                                  |

**Remember:** high bias underfits and high variance overfits. On this exam, statistical bias is a different idea from fairness bias against groups.

### Transparency vs Explainability

|                     | Transparency                                              | Explainability                                 |
| ------------------- | --------------------------------------------------------- | ---------------------------------------------- |
| Scope               | The model as a whole                                      | A single prediction or answer                  |
| Question it answers | How was this model built, and how does it behave overall? | Why did it produce this output for this input? |
| Covers              | Design, training data, performance, limitations           | The factors that drove one decision            |
| AWS tool            | Amazon SageMaker Model Cards                              | Amazon SageMaker Clarify (feature attribution) |
| Exam cue            | "document the model's purpose, data, and limitations"     | "why was this loan denied?"                    |

**Remember:** transparency describes the model and explainability justifies one decision. Model Cards document, and Clarify explains.

### Amazon SageMaker Clarify vs SageMaker Model Monitor vs Amazon A2I

|                 | SageMaker Clarify                                     | SageMaker Model Monitor                            | Amazon Augmented AI (A2I)               |
| --------------- | ----------------------------------------------------- | -------------------------------------------------- | --------------------------------------- |
| What it does    | Detects bias in data and models; explains predictions | Watches deployed models for data and quality drift | Routes predictions to human reviewers   |
| When you use it | When checking data, a model, or a single prediction   | Continuously, after deployment                     | At prediction time, for selected cases  |
| Triggered by    | A need to check fairness or explain a result          | Production performance degrading                   | Low confidence or sensitive predictions |
| Exam cue        | "detect bias", "feature attribution"                  | "accuracy drifting in production"                  | "human review of uncertain predictions" |

**Remember:** Clarify checks for bias and explains, Model Monitor watches for drift, and A2I brings in a person.

### Interpretable Models vs Black-Box Models

|                                    | Interpretable models                                    | Black-box models                       |
| ---------------------------------- | ------------------------------------------------------- | -------------------------------------- |
| Examples                           | Linear or logistic regression, decision trees           | LLMs, deep neural networks             |
| Can a person follow the reasoning? | Yes                                                     | No                                     |
| Accuracy on complex tasks          | Often lower                                             | Often higher                           |
| Fits                               | Lending, hiring, medical, and other regulated decisions | Recommendations, ranking, ad targeting |
| Exam cue                           | "must justify each decision to regulators"              | "maximize accuracy", "low-stakes"      |

**Remember:** the higher the stakes of a wrong decision, the stronger the case for an interpretable model or an explainability tool, even at some cost in accuracy.

## Domain 5: Security, Compliance, and Governance for AI Solutions

### AWS Config vs AWS CloudTrail

|                          | AWS Config                                          | AWS CloudTrail                                     |
| ------------------------ | --------------------------------------------------- | -------------------------------------------------- |
| What it records          | Resource configuration and how it changes over time | API calls and account activity                     |
| Question it answers      | Is this resource configured as our rules require?   | Who did what, when, and from where?                |
| Evaluates against rules? | Yes, flags noncompliant resources                   | No, it is a record of events                       |
| AI example               | Confirm the training-data bucket stays encrypted    | See who invoked a model or changed its permissions |
| Exam cue                 | "configuration history", "compliance over time"     | "audit trail of API calls"                         |

**Remember:** Config records state and CloudTrail records actions. Use Config to spot that a bucket went noncompliant and CloudTrail to find the call that did it.

### AWS Audit Manager vs AWS Artifact

|                  | AWS Audit Manager                                             | AWS Artifact                                                    |
| ---------------- | ------------------------------------------------------------- | --------------------------------------------------------------- |
| What it is       | Automated evidence collection mapped to compliance frameworks | Self-service portal for AWS's compliance reports and agreements |
| Whose compliance | Yours (your accounts and workloads)                           | AWS's (the infrastructure underneath)                           |
| Output           | Organized assessments of evidence against controls            | Downloadable SOC, ISO, PCI and similar reports                  |
| Exam cue         | "collect audit evidence against a framework"                  | "download AWS's SOC 2 or ISO report"                            |

**Remember:** Audit Manager gathers evidence about your environment, and Artifact hands you AWS's audit reports about its own.

### Amazon Inspector vs AWS Trusted Advisor

|            | Amazon Inspector                                         | AWS Trusted Advisor                                                                |
| ---------- | -------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| What it is | Automated vulnerability management                       | Account-wide best-practice checker                                                 |
| Looks at   | Workloads such as compute instances and container images | Your account configuration across security, cost, performance, and fault tolerance |
| Finds      | Software vulnerabilities and unintended network exposure | Deviations such as overly permissive access or unused resources                    |
| Exam cue   | "scan for vulnerabilities"                               | "best-practice recommendations", "cost and security checks"                        |

**Remember:** Inspector looks for exploitable weaknesses in workloads, and Trusted Advisor looks for places the account strays from AWS best practice.

### Amazon Macie vs Amazon Bedrock Guardrails (for PII)

|                       | Amazon Macie                                                                      | Amazon Bedrock Guardrails                                      |
| --------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| What it is            | ML-based discovery of sensitive data                                              | Safety policies applied to generative AI prompts and responses |
| Where it acts         | Data stored in Amazon S3                                                          | Live requests to and from a model in Bedrock                   |
| When                  | Before training or fine-tuning, while the data sits in storage                    | At inference time, on every interaction                        |
| What it does with PII | Shows which sensitive data is present and its location, for you to mask or delete | Redacts or blocks it in the prompt or response                 |
| Exam cue              | "find PII in training data"                                                       | "stop a chatbot from exposing personal data"                   |

**Remember:** Macie finds sensitive data at rest before a model uses it, and Guardrails stops it passing through a live GenAI conversation.

### Encryption at Rest vs Encryption in Transit

|                | Encryption at rest                                                     | Encryption in transit                                               |
| -------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Protects       | Stored data: training sets in S3, model artifacts, vector stores, logs | Data moving over the network: prompts to a model and responses back |
| Mechanism      | Keys managed in AWS KMS (AWS managed or customer managed)              | TLS (HTTPS)                                                         |
| Guards against | Someone reaching the storage and bypassing access controls             | Data being read or altered on the wire                              |
| Exam cue       | "encrypt the training data bucket", "control key rotation"             | "secure the connection to the model"                                |

**Remember:** a complete answer encrypts both. An option that covers only one state is the usual distractor.

[← Back to the study guide](README.md)
