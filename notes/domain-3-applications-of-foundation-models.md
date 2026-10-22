# Domain 3: Applications of Foundation Models (28%)

The heaviest-weighted domain. It covers the design choices behind an FM application (which model, which settings, RAG or customization), prompt engineering, how FMs are trained and fine-tuned, and how to evaluate them. Most questions describe a need and ask for the lightest approach, technique, or metric that fits.

## 3.1 Describe design considerations for applications that use foundation models (FMs)

| Selection criterion       | What to check                                | Wins when the scenario says      |
| ------------------------- | -------------------------------------------- | -------------------------------- |
| Cost                      | Price per token; bigger models cost more     | "tight budget", "high volume"    |
| Modality                  | Text, image, audio, or multi-modal           | "analyze images and text"        |
| Latency                   | Response speed                               | "real-time chat"                 |
| Multi-lingual             | Supported languages                          | "users in several languages"     |
| Model size and complexity | Capability vs speed and price                | "simple task", "keep it cheap"   |
| Customization             | How far it can be adapted (e.g. fine-tuning) | "adapt to our domain"            |
| Input/output length       | Max tokens in and out                        | "long documents", "long answers" |
| Prompt caching            | Reusing repeated prompt content              | "same long prefix on every call" |

- **Inference parameters** change each response, never the model itself:

| Parameter                  | Effect                                                                                                    |
| -------------------------- | --------------------------------------------------------------------------------------------------------- |
| Temperature                | Lower = focused, consistent, factual. Higher = varied, creative.                                          |
| Top-p                      | Samples only from the smallest set of tokens whose combined probability reaches p. Lower = safer wording. |
| Top-k                      | Samples only from the k most likely next tokens. Smaller = narrower choice.                               |
| Max tokens / output length | Caps answer length (and cost). Too low truncates answers.                                                 |
| Input length               | Bounded by the context window.                                                                            |

- **Temperature cues:** "deterministic", "repeatable", "factual extraction" → lower it. "Brainstorm", "creative copy" → raise it.
- **Retrieval Augmented Generation (RAG):** at query time, search a knowledge source for relevant passages, insert them into the prompt, and have the model answer from them.
  - Solves: frozen training knowledge and no access to private documents.
  - Reduces hallucination and keeps answers current with **no retraining**.
  - Uses: internal knowledge assistants, support bots over product manuals, research tools that cite sources.
  - **Amazon Bedrock Knowledge Bases** = managed RAG. It chunks documents, creates embeddings, stores them, retrieves at query time, and passes results to the model.
- **Vector stores for embeddings on AWS:**
  - Amazon OpenSearch Service (vector search; a common RAG choice)
  - Amazon Aurora (via PostgreSQL compatibility)
  - Amazon Neptune (graph database with vector search)
  - Amazon RDS for PostgreSQL (pgvector extension)

| Customization approach                   | What changes                                       | Cost and effort |
| ---------------------------------------- | -------------------------------------------------- | --------------- |
| Prompt engineering / in-context learning | Only the prompt                                    | Lowest          |
| RAG                                      | Knowledge added at request time                    | Low to moderate |
| Fine-tuning                              | Model weights, using your labeled examples         | Higher          |
| Continuous pre-training                  | Model weights, using lots of unlabeled domain data | Very high       |
| Pre-training from scratch                | A brand-new model                                  | Highest         |

- **Model distillation:** train a smaller, faster, cheaper model to mimic a larger one. Cue: "reduce ongoing inference cost".
- **Rule:** start with the cheapest option that meets the need. Building a new model from scratch is rarely the right answer for a business app.
- **AI agent** = FM (reasoning) + tools (APIs, lookups) + orchestration (deciding and chaining steps). A chatbot explains how to change an address; an agent looks up the order and changes it. Uses: customer-service actions, booking or IT workflows, combining data from several systems.

📖 Full lesson: [Foundation Model Design: Selection, RAG, and Customization (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/foundation-model-design-rag-customization/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

## 3.2 Choose effective prompt engineering techniques

- **Prompt constructs:**
  - Instruction: the task, stated plainly.
  - Context: background, audience, or role.
  - Input data: the content to act on.
  - Examples: sample input/output pairs showing format or style.
  - Negative prompt: what to avoid ("don't mention competitors").
- **Diagnose a weak prompt:** off-topic answer → add context; wrong format → add an example; unwanted content → add a negative prompt.

| Technique              | Examples in the prompt               | Use when                                                                                |
| ---------------------- | ------------------------------------ | --------------------------------------------------------------------------------------- |
| Zero-shot              | None                                 | Simple tasks the model already understands                                              |
| Single-shot (one-shot) | One                                  | One sample is enough to show the format                                                 |
| Few-shot               | Several (typically 2 to 5)           | The pattern or labeling scheme isn't obvious; costs more tokens                         |
| Chain-of-thought       | None or a few                        | Multi-step reasoning; ask it to work step by step (more output tokens, better accuracy) |
| Prompt template        | Reusable structure with placeholders | Many consistent requests across an app or team                                          |

- **Benefits:** better response quality, cheap and fast experimentation, discovery of what the model can do, and instruction-level guardrails (e.g. refuse off-topic requests).
- **Best practices:** be specific (format, length, tone, audience), put a clear instruction up front, stay concise, give context and examples, iterate on wording.

| Risk             | What the attacker or failure does                                                                          |
| ---------------- | ---------------------------------------------------------------------------------------------------------- |
| Prompt injection | Hides instructions in input (a document, message, web page) so the model ignores its original instructions |
| Jailbreaking     | Crafts input to get around safety rules and produce restricted content                                     |
| Hijacking        | Overrides intended instructions to redirect the model to the attacker's goal                               |
| Poisoning        | Corrupts the examples, context, or data the model relies on                                                |
| Exposure         | Leaks a system prompt, private data, or confidential context                                               |

- **Root cause:** a model cannot reliably tell trusted instructions apart from untrusted input, so anything in the prompt may be followed.
- **Amazon Bedrock Prompt Management:** create, store, version, compare, reuse, and roll back prompts centrally. Cue: "version prompts", "roll back a prompt change", "reuse approved prompts across teams".

📖 Full lesson: [Prompt Engineering Techniques: Zero-Shot to Chain-of-Thought (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/prompt-engineering-techniques-aif/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

## 3.3 Describe the training and fine-tuning process for FMs

| Element                 | Data                                | Purpose                                              | Relative cost |
| ----------------------- | ----------------------------------- | ---------------------------------------------------- | ------------- |
| Pre-training            | Massive, unlabeled                  | Build general knowledge from nothing                 | Highest       |
| Continuous pre-training | More unlabeled domain data          | Deepen subject knowledge of an existing model        | High          |
| Fine-tuning             | Smaller, labeled input/output pairs | Change behavior for a task or style                  | Moderate      |
| Distillation            | Outputs of a large "teacher" model  | Produce a small "student" that is cheaper and faster | Lower to run  |

- **Pre-training** is done by model providers; you consume the result. **Continuous pre-training** fits when you have plenty of domain text (medical, legal) but no labeled task examples yet.
- **Fine-tuning** updates weights, so behavior changes on every request. Good for brand tone, fixed output formats, your own ticket categories. Costs: labeled data, and retraining when the task or data changes.
- **Fine-tuning methods:**
  - Instruction tuning: better at following instructions across many tasks.
  - Domain adaptation: specializes for a field's vocabulary and concepts.
  - Transfer learning: reuses features learned in pre-training, which is why fine-tuning needs far less data.
  - Continuous pre-training: also listed as a method, for deeper domain knowledge before task tuning.
- **Preparing fine-tuning data:**
  - Curation: relevant, clean, deduplicated examples.
  - Governance: access control, privacy, licensing, and provenance.
  - Size: enough examples, but quality beats volume.
  - Labeling: accurate and consistent, since the model copies what it's shown.
  - Representativeness: covers the real range of users and inputs. Skewed data produces a biased model.
- **RLHF (reinforcement learning from human feedback):** people rank several outputs for the same prompt, the rankings train a reward model, and the FM is tuned to score higher against it. Result: more helpful, safer, better at following instructions. Cue: "humans rank responses".

|                    | Fine-tuning                             | RAG                                             | Prompt engineering                   |
| ------------------ | --------------------------------------- | ----------------------------------------------- | ------------------------------------ |
| Changes the model? | Yes (weights)                           | No                                              | No                                   |
| Best for           | Consistent style, format, task behavior | Current or private knowledge that changes often | Quick, cheap guidance and formatting |

- **Trap:** frequently changing documents point to RAG, not fine-tuning. Real apps often combine all three.

📖 Full lesson: [Training and Fine-Tuning Foundation Models](https://www.savemycert.com/revision/aws-ai-practitioner/foundation-model-training-fine-tuning/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

## 3.4 Describe methods to evaluate FM performance

- **Approaches:**
  - Human evaluation (human-in-the-loop): people rate helpfulness, tone, safety, or pick the better of two outputs. Best for subjective quality; slow and costly.
  - Benchmark datasets: standardized test sets with expected answers; fair, repeatable, cheap to rerun. Limitation: a good benchmark score may not carry over to your own data.
  - Amazon Bedrock Model Evaluation: managed service offering automatic evaluation (built-in metrics on tasks such as summarization, Q&A, classification, using curated or your own datasets) and human evaluation (your reviewers or an AWS-managed team). Cue: "compare FMs on AWS without building a pipeline".

| Metric         | Measures                                                       | Use for                                       |
| -------------- | -------------------------------------------------------------- | --------------------------------------------- |
| ROUGE          | Overlap with a reference summary                               | Summarization                                 |
| BLEU           | Closeness to reference translations                            | Machine translation                           |
| BERTScore      | Semantic similarity via embeddings, not just shared words      | Paraphrases, meaning-preserving output        |
| LLM-as-a-judge | A capable model grades another model's output against criteria | Open-ended text at scale, cheaper than people |

- **Picking one:** reference text + surface overlap → ROUGE (summaries) or BLEU (translations). Meaning over wording → BERTScore. Subjective, open-ended quality → human evaluation, scaled with LLM-as-a-judge.
- **Traps:** BLEU or ROUGE for a chatbot's helpfulness is wrong. Precision, recall, and F1 (Domain 1) measure classic predictive models, not generated text.
- **Business objectives:** does the FM raise productivity, increase user engagement, and handle the tasks it was designed for? Good text scores alone don't prove value.
- **Evaluating applications, not just models:**
  - RAG: were the retrieved documents relevant, and was the answer accurate and grounded in them? Bad retrieval sinks a good model.
  - Agents: was the task completed, with the right tools?
  - Workflows: judge the end-to-end result across all steps.
- **Alignment metrics:** task completion rate, user satisfaction (ratings, feedback), cost per interaction (rises with token usage).

📖 Full lesson: [Evaluating Foundation Model Performance](https://www.savemycert.com/revision/aws-ai-practitioner/evaluating-foundation-model-performance/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

[← Back to the study guide](../README.md)
