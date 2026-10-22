# Domain 2: Fundamentals of GenAI (24%)

This domain covers the core vocabulary of generative AI, what GenAI does well and badly in a business setting, and the AWS services used to build GenAI applications. Expect definition questions ("which term is this?") and service-matching questions ("which AWS service fits?").

## 2.1 Explain the basic concepts of generative AI (GenAI)

- **Generative AI** creates new content; traditional ML mostly predicts a label or a number.
- **Foundation model (FM):** a large, general-purpose model trained on wide-ranging data, so a single model can serve many tasks. **LLM** = an FM specialized for text.
- **Token:** the basic piece of text a model processes (a word, a fragment of a word, or punctuation). Roughly four characters of English per token. Prompts, answers, limits, and bills are all counted in tokens.
- **Context window:** the maximum number of tokens a model can handle in one call, covering input plus output.
- **Chunking:** splitting a large document into smaller sections so an application can store and retrieve only the relevant parts. Tokenizing is what the model does; chunking is what the application does.
- **Embedding:** a numeric representation of meaning. It takes the form of a **vector** (an ordered list of numbers). Similar meanings produce nearby vectors, which powers semantic search and recommendations.
- **Vector database:** stores embeddings and quickly finds the nearest matches.
- **Pipeline order to remember:** document → chunks → embeddings (vectors) → stored → query embedded → closest vectors retrieved.

| Model type            | What it does                                                                   | Exam cue                              |
| --------------------- | ------------------------------------------------------------------------------ | ------------------------------------- |
| Transformer-based LLM | Generates text; the attention mechanism weighs how tokens relate to each other | "architecture behind modern LLMs"     |
| Multi-modal model     | Takes in or produces more than one data type (text + image, etc.)              | "image and a text question together"  |
| Diffusion model       | Generates images by refining random noise step by step                         | "create a picture from a text prompt" |

- **Use cases:** text drafting, summarization, image/video/audio generation, AI assistants and customer-service agents, translation, code generation, semantic search, recommendation engines. Map the verb in the scenario (summarize, translate, generate, recommend) to the use case.
- **FM lifecycle, in order:**
  1. Data selection
  2. Model selection
  3. Pre-training (broad knowledge; the most compute-intensive and expensive step)
  4. Fine-tuning (narrower, task-specific data)
  5. Evaluation
  6. Deployment
  7. Feedback (loops back into evaluation and tuning)
- **Token-based pricing:** you pay for input tokens (prompt plus any attached context) and output tokens (the reply). Longer prompts and longer answers cost more, and long inputs can add latency. Controls: trim prompts, send only relevant passages, cap output length.
- **Context engineering:** choosing what the model sees, how much, and when. The model only knows its training plus what is in the prompt, so good context drives quality, but too much wastes tokens or overflows the window.
- **Agentic building blocks:**
  - Tool usage: calling functions or APIs to get data or act.
  - Memory management: carrying information across steps or sessions.
  - Workflow orchestration: sequencing and chaining steps toward a goal.
  - Multi-agent systems: several specialized agents splitting a problem, plus the communication patterns they use to coordinate.
- **Model Context Protocol (MCP):** a standard interface for connecting agents to external systems and data, replacing one-off integrations. Cue: "connect an agent to external tools or data".

📖 Full lesson: [Generative AI Concepts: Tokens, Embeddings, and Foundation Models (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/generative-ai-concepts-tokens-embeddings/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

## 2.2 Understand the capabilities and limitations of GenAI for solving business problems

| Advantage                 | Means                                                          | Limitation               | Means                                                                          |
| ------------------------- | -------------------------------------------------------------- | ------------------------ | ------------------------------------------------------------------------------ |
| Adaptability              | One model covers many tasks; change the prompt, not the system | Hallucination            | Confidently states false or invented information                               |
| Responsiveness            | Useful output in seconds                                       | Limited interpretability | Hard to explain why a given output appeared                                    |
| Conversational capability | Natural back-and-forth dialogue; no training for users         | Inaccuracy               | Output can be wrong because the model predicts likely text, not verified facts |
| Content generation        | Creates original text, images, code                            | Nondeterminism           | The same prompt can return different answers                                   |

- **Also weigh:** data privacy (prompts may hold sensitive data) and cost (large models at scale add up under token pricing).
- **Hallucination** is the most tested limitation. It carries financial, legal, and trust risk (a made-up fee policy, a wrong dosage). You cannot eliminate it, only reduce it: ground answers in verified documents, keep a human reviewing high-stakes output, and validate before it reaches users.
- **Trigger phrases:**
  - "states false facts confidently" → hallucination
  - "same prompt, different answers" → nondeterminism
  - "can't justify the output to a regulator" → interpretability
- **Model selection factors** (they trade off against each other):
  - Model type and capabilities (text only vs multi-modal, supported tasks)
  - Performance requirements (accuracy the task demands)
  - Cost (per-token price and total spend at volume)
  - Latency (live chat vs overnight batch)
  - Model size and complexity (bigger is often more capable but slower and pricier)
  - Constraints and compliance (regulation, security, data residency)
- **Pattern:** the question states one priority ("lowest latency", "tight budget", "strict compliance"); pick the matching factor.

| Business metric          | Measures                                     | Pick it when the goal is    |
| ------------------------ | -------------------------------------------- | --------------------------- |
| ROI                      | Value gained vs cost to build and run        | "Is it worth the cost?"     |
| Efficiency               | Time or effort saved                         | Faster task handling        |
| Conversion rate          | Share of users who complete a desired action | More purchases or sign-ups  |
| Average revenue per user | Revenue per user on average                  | Monetization per user       |
| Customer lifetime value  | Total expected revenue over the relationship | Long-term customer worth    |
| Accuracy                 | How often output is correct                  | Trust and quality           |
| Cross-domain performance | Quality across several tasks or areas        | One model serving many uses |

- **Judgment the exam rewards:** "adopt with guardrails", not "always use" or "never use". Name the benefit, name the specific risk, and pick a mitigation and a success metric.

📖 Full lesson: [Generative AI Capabilities and Limitations for Business (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/generative-ai-capabilities-limitations/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

## 2.3 Describe AWS infrastructure and technologies for building GenAI applications

| Scenario                                                                          | Service                  |
| --------------------------------------------------------------------------------- | ------------------------ |
| Call foundation models from several providers through one managed, serverless API | Amazon Bedrock           |
| Build, train, fine-tune, or host your own model with full control                 | Amazon SageMaker AI      |
| Deploy pre-trained, publicly available models inside SageMaker and fine-tune them | SageMaker JumpStart      |
| AI assistant for employees over company data                                      | Amazon Q Business        |
| AI assistant for developers (explain code, suggest changes)                       | Amazon Q Developer       |
| Agentic, AI-assisted software development environment                             | Kiro                     |
| Open-source toolkit for writing agents in code                                    | Strands Agents           |
| Runtime and services to deploy and operate agents securely at scale               | Amazon Bedrock AgentCore |

- **Amazon Bedrock:** no servers, GPUs, or clusters to manage. Switch models by changing the model ID. Built-in features you should recognize: **Knowledge Bases** (RAG over your data), **Agents** (multi-step tasks via APIs and tools), **Guardrails** (safety and content filters on inputs and outputs).
- **SageMaker AI vs Bedrock:** SageMaker AI gives control over instances, training jobs, and endpoints, and needs ML and operations skills. Bedrock needs little expertise and ships fastest. Many teams start on Bedrock and add SageMaker AI where a custom model justifies the work.
- **Quick test:** calling a model → Bedrock; building your own model → SageMaker AI; an assistant that helps people → Amazon Q.
- **Advantages of managed AWS GenAI services:** accessibility and a lower barrier to entry (no GPUs or data-science team needed), efficiency (AWS handles provisioning, scaling, and patching), cost-effectiveness (pay for use; pick a smaller model when it is good enough), speed to market (prototype in days), and meeting business objectives without a large upfront commitment.
- **Infrastructure benefits:**
  - Security: encryption in transit and at rest, IAM access control. Bedrock does not use your prompts and data to train the base models.
  - Compliance: services run within many AWS compliance programs.
  - Responsibility: tools such as Bedrock Guardrails.
  - Safety: shared responsibility model, private networking, monitoring.
- **Cost tradeoffs:**

|             | On-demand                                            | Provisioned Throughput                                                                  |
| ----------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------- |
| How you pay | Per input and output token, no commitment            | Reserved model capacity at an hourly rate                                               |
| Best for    | Variable, spiky, low-volume, or experimental traffic | Steady, predictable, high-volume traffic                                                |
| Other notes | Simplest way to start                                | Lower effective cost per request at scale; required for some custom (fine-tuned) models |

- **Other cost levers:** model size (larger models usually cost more per token), latency, availability and redundancy across AZs, and Regional coverage (not every model is offered in every Region; closer Regions cut latency).

📖 Full lesson: [AWS Infrastructure and Services for Building GenAI Applications](https://www.savemycert.com/revision/aws-ai-practitioner/aws-genai-services-bedrock-sagemaker/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

[← Back to the study guide](../README.md)
