# AIF-C01 Sample Questions with Answers

20 worked practice questions for the **AWS Certified AI Practitioner (AIF-C01)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [AIF-C01 practice questions](https://www.savemycert.com/practice/aws-ai-practitioner/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide) on SaveMyCert.

## Question 1

*Fundamentals of AI and ML*

**Which statement correctly describes the relationship between artificial intelligence (AI), machine learning (ML), and deep learning?** Choose one.

- **a.** Machine learning and AI are unrelated fields that only occasionally overlap.
- **b.** Deep learning contains machine learning, which contains AI.
- **c.** AI is a subset of machine learning, which is a subset of deep learning.
- **d.** Deep learning is a subset of machine learning, and machine learning is a subset of AI.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Machine learning is a part of AI, so they are nested rather than separate fields.
- **b** ❌ This inverts the nesting; deep learning is the innermost, most specialized subset, not the container.
- **c** ❌ This reverses the hierarchy; AI is the widest circle, not the narrowest.
- **d** ✅ AI is the broadest field, ML is a subset that learns from data, and deep learning is a subset of ML that uses multi-layer neural networks.

**The concept.** AI, ML, and deep learning form a nested hierarchy from broadest to most specialized.

**Why this is correct.** AI is any technique that makes a machine mimic human intelligence, ML is the subset that learns patterns from data, and deep learning is the subset of ML built on multi-layer neural networks, so option A orders them correctly. The other options reverse or break this nesting, which the exam treats as a clear error.

**How to reason it out**

1. Start with the widest term: AI covers all machine intelligence, including rule-based systems.
2. Place ML inside AI as the data-learning subset, and deep learning inside ML as the neural-network subset.
3. Confirm the order runs AI, then ML, then deep learning from outside to inside.

> **Exam tip:** AI contains ML, and ML contains deep learning.

</details>

📖 Learn this topic: [AI vs ML vs Deep Learning: Core AIF-C01 Concepts and Terminology](https://www.savemycert.com/revision/aws-ai-practitioner/ai-ml-concepts-terminology/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 2

*Fundamentals of AI and ML*

**What best describes agentic AI?** Choose one.

- **a.** A rule-based system that follows fixed hand-written logic with no learning.
- **b.** A statistical method that only predicts a single continuous number.
- **c.** A generative AI system that can plan and take multi-step actions using memory and tools to reach a goal.
- **d.** A data-labeling process used to prepare examples for supervised learning.

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ That describes classic rule-based AI, which does not plan or learn the way an agentic system does.
- **b** ❌ Predicting a continuous number is regression, a specific ML technique, not agentic AI.
- **c** ✅ Agentic AI uses a generative model as a reasoning engine and adds memory and tool use so it can act, not just respond.
- **d** ❌ Labeling data is a preparation step for supervised learning, unrelated to autonomous multi-step action.

**The concept.** Agentic AI extends generative AI so a system can plan and carry out multi-step tasks with tools.

**Why this is correct.** Agentic AI is best understood as generative AI that acts: it reasons with a generative model, remembers context, and calls tools to complete a goal, which matches option A. Rule-based logic, regression, and data labeling are different concepts the distractors use as look-alikes.

**How to reason it out**

1. Recognize that agentic AI is built on top of generative AI.
2. Note the added ingredients: memory, tool use, and multi-step planning toward a goal.
3. Distinguish it from a system that merely answers one prompt.

> **Exam tip:** Agentic AI is generative AI that plans and takes action using tools.

</details>

📖 Learn this topic: [AI vs ML vs Deep Learning: Core AIF-C01 Concepts and Terminology](https://www.savemycert.com/revision/aws-ai-practitioner/ai-ml-concepts-terminology/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 3

*Fundamentals of AI and ML*

**A company needs software to calculate sales tax, a task that has one exact correct answer defined by a fixed rule. Why is machine learning generally NOT the right tool here?** Choose one.

- **a.** Machine learning is always more expensive than any alternative.
- **b.** Machine learning cannot process numeric data.
- **c.** Machine learning can only be used for image tasks.
- **d.** Machine learning produces probabilistic predictions, not the guaranteed exact answer this task requires.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Cost varies by case; the decisive issue here is the need for an exact deterministic answer, not cost alone.
- **b** ❌ Machine learning routinely handles numeric data; that is not the reason it is unsuitable here.
- **c** ❌ Machine learning applies to many data types, so this is simply false.
- **d** ✅ Tax calculation has one deterministic correct result, so a predictive model that is only usually right is inappropriate.

**The concept.** AI/ML is the wrong tool when a task needs a guaranteed exact answer rather than a prediction.

**Why this is correct.** Because sales tax has one exact answer defined by a rule, a probabilistic model adds needless uncertainty, making option A correct. The other options state falsehoods about ML or overgeneralize about cost, so they miss the real reason.

**How to reason it out**

1. Check whether the task needs one exact, rule-defined answer.
2. Recognize that ML gives probabilistic predictions, not guarantees.
3. Conclude that deterministic rules, not ML, fit exact-answer tasks.

> **Exam tip:** Use conventional rules, not ML, when an exact guaranteed answer is required.

</details>

📖 Learn this topic: [Practical AI Use Cases and the AWS AI Service Catalog (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/ai-ml-use-cases-aws-services/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 4

*Fundamentals of AI and ML*

**A data science team is planning an AI/ML project and wants to follow the standard development lifecycle. Which sequence lists the pipeline stages in the correct order?** Choose one.

- **a.** Data preparation, data collection, deployment, model training, monitoring, evaluation
- **b.** Deployment, monitoring, model training, data collection, data preparation, evaluation
- **c.** Model training, data collection, data preparation, deployment, evaluation, monitoring
- **d.** Data collection, data preparation, model training, evaluation and tuning, deployment, monitoring

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Preparation cannot precede collection, and a model must be trained and evaluated before it is deployed, not after.
- **b** ❌ Deployment is near the end of the lifecycle; a model must exist before it can be deployed, so this order is reversed.
- **c** ❌ You cannot train a model before collecting and preparing the data it learns from, so training cannot come first.
- **d** ✅ This is the standard order: raw data is gathered, cleaned and shaped, used to train a model, tested and tuned, deployed, then watched in production.

**The concept.** The AI/ML pipeline runs through ordered stages because each stage consumes the output of the one before it.

**Why this is correct.** The correct flow is data collection to data preparation to model training to evaluation and tuning to deployment to monitoring (and then retraining). The other orders place training or deployment before the data work that makes them possible, which is impossible in practice.

**How to reason it out**

1. Recall that a model can only learn from data that has already been collected and prepared.
2. Confirm that evaluation and tuning happen before a model is trusted enough to deploy.
3. Place monitoring last, because it observes a model that is already running.

> **Exam tip:** Memorize the pipeline as a single ordered story: collect, prepare, train, evaluate, deploy, monitor, retrain.

</details>

📖 Learn this topic: [The AI/ML Development Lifecycle & MLOps: Pipeline, Models & Metrics](https://www.savemycert.com/revision/aws-ai-practitioner/ai-ml-development-lifecycle-mlops/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 5

*Fundamentals of GenAI*

**In generative AI, what is a token?** Choose one.

- **a.** A large document split into smaller pieces before it is sent to a model.
- **b.** A numerical representation of the meaning of a piece of content.
- **c.** A small unit of text, such as a word or part of a word, that a language model reads and generates.
- **d.** A security credential used to authenticate calls to a model service.

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Splitting a large document into pieces is chunking, not a token.
- **b** ❌ That describes an embedding, not a token.
- **c** ✅ This is the definition of a token; models process text as sequences of these small units.
- **d** ❌ An access or API token is a security concept, not the text unit used in generative AI.

**The concept.** A token is the small unit of text, often a word or part of a word, that a language model reads and produces.

**Why this is correct.** Language models do not process letters or whole documents directly; they process sequences of tokens, so option A is correct. An embedding is a numerical representation of meaning, an access token is a security credential, and splitting a document is chunking, which is why the other options are wrong.

**How to reason it out**

1. Recall that models work on sequences of small text units.
2. Match the definition of that unit to the term token.
3. Rule out embedding, credential, and chunking as different concepts.

> **Exam tip:** A token is the small unit of text a model reads and generates.

</details>

📖 Learn this topic: [Generative AI Concepts: Tokens, Embeddings, and Foundation Models (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/generative-ai-concepts-tokens-embeddings/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 6

*Fundamentals of GenAI*

**A company wants to make a 200-page product manual searchable by a generative AI application. It first splits the manual into smaller sections of a few paragraphs each. What is this practice called?** Choose one.

- **a.** Chunking
- **b.** Fine-tuning
- **c.** Tokenizing
- **d.** Embedding

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Chunking splits a large document into smaller, manageable pieces for processing or retrieval.
- **b** ❌ Fine-tuning further trains a model on task-specific data; it does not divide a document.
- **c** ❌ Tokenizing breaks text into the tiny units a model reads, not a document into paragraph-sized sections.
- **d** ❌ Embedding turns content into numbers that capture meaning; it does not split a document into sections.

**The concept.** Chunking means dividing a large document into smaller pieces so an application can manage, store, and retrieve it.

**Why this is correct.** A 200-page manual cannot fit in one context window, so splitting it into paragraph-sized sections is chunking, making option A correct. Tokenizing produces tiny model-level units, fine-tuning is a training step, and embedding converts content to numbers, so those distractors describe different operations.

**How to reason it out**

1. Notice the action: a large document is broken into smaller sections.
2. Match that action to chunking.
3. Separate it from tokenizing, which operates at the level of small text units.

> **Exam tip:** Chunking splits a large document into smaller pieces an application can handle.

</details>

📖 Learn this topic: [Generative AI Concepts: Tokens, Embeddings, and Foundation Models (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/generative-ai-concepts-tokens-embeddings/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 7

*Fundamentals of GenAI*

**A single foundation model is used to summarize documents, draft emails, and answer customer questions without building a separate system for each task. Which advantage of generative AI does this illustrate?** Choose one.

- **a.** Adaptability
- **b.** Interpretability
- **c.** Nondeterminism
- **d.** Latency

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Adaptability means one model can handle many different tasks just by changing the prompt.
- **b** ❌ Interpretability concerns explaining a model's output; it is not about covering many tasks.
- **c** ❌ Nondeterminism is a limitation about varying outputs, not an advantage about handling many tasks.
- **d** ❌ Latency is a performance factor, not the advantage of one model covering many tasks.

**The concept.** Adaptability is the advantage that one foundation model can handle many tasks by changing the prompt.

**Why this is correct.** Covering summarizing, drafting, and answering with one model is adaptability, so option A is correct. Nondeterminism and interpretability are limitations, and latency is a selection factor, so none describe this strength.

**How to reason it out**

1. Note that one model covers several different tasks.
2. Match many tasks from one model to adaptability.
3. Rule out the limitation and performance terms.

> **Exam tip:** Adaptability means one model handles many tasks by changing the prompt.

</details>

📖 Learn this topic: [Generative AI Capabilities and Limitations for Business (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/generative-ai-capabilities-limitations/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 8

*Fundamentals of GenAI*

**A development team wants to access foundation models from several providers through a single managed API, without running or managing any servers. Which AWS service best fits this need?** Choose one.

- **a.** Amazon EC2
- **b.** Amazon Q Developer
- **c.** Amazon Bedrock
- **d.** Amazon SageMaker AI

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ EC2 provides raw virtual servers you must manage yourself, which is the opposite of a serverless managed foundation-model service.
- **b** ❌ Amazon Q Developer is an AI assistant for software teams, not a service for calling foundation models from application code.
- **c** ✅ Amazon Bedrock is a fully managed, serverless service that provides access to foundation models from multiple providers through one API.
- **d** ❌ SageMaker AI is for building, training, and hosting your own models with full control, not for calling ready-made models through one managed API.

**The concept.** Amazon Bedrock is the managed, serverless path to foundation models on AWS.

**Why this is correct.** Bedrock gives access to models from Amazon and other leading AI companies through a single API with no servers to manage, matching the scenario exactly. SageMaker AI is for building your own models, EC2 is unmanaged infrastructure, and Amazon Q is an assistant rather than an API to call models.

**How to reason it out**

1. Notice the keywords: multiple providers, single managed API, no servers to manage.
2. Map serverless managed access to foundation models to Amazon Bedrock.
3. Reject services that require managing infrastructure or that are assistants.

> **Exam tip:** Managed, serverless access to foundation models through one API means Amazon Bedrock.

</details>

📖 Learn this topic: [AWS Infrastructure and Services for Building GenAI Applications](https://www.savemycert.com/revision/aws-ai-practitioner/aws-genai-services-bedrock-sagemaker/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 9

*Fundamentals of GenAI*

**Which statement best describes an embedding in generative AI?** Choose one.

- **a.** The maximum amount of text a model can consider at once.
- **b.** A numerical representation of content, produced so that items with similar meaning have similar numbers.
- **c.** A step that trains a foundation model on a broad dataset.
- **d.** A small unit of text that a model reads one at a time.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ That describes the context window, not an embedding.
- **b** ✅ This is exactly what an embedding is: meaning encoded as numbers, with similar meanings mapping to similar values.
- **c** ❌ That describes pre-training, which is unrelated to representing meaning as numbers.
- **d** ❌ That is a token, not an embedding.

**The concept.** An embedding is a numerical representation of a piece of content, created so similar meanings produce similar numbers.

**Why this is correct.** Embeddings let applications compare meaning by comparing numbers, so option A is correct. A token is a text unit, the context window is a size limit, and pre-training is a training stage, so none of the other options describe an embedding.

**How to reason it out**

1. Identify the key phrase: representing meaning as numbers.
2. Match it to the term embedding.
3. Eliminate token, context window, and pre-training as different concepts.

> **Exam tip:** An embedding encodes meaning as numbers so similar meanings map to similar values.

</details>

📖 Learn this topic: [Generative AI Concepts: Tokens, Embeddings, and Foundation Models (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/generative-ai-concepts-tokens-embeddings/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 10

*Applications of Foundation Models*

**What does Retrieval Augmented Generation (RAG) do?** Choose one.

- **a.** Retrieves relevant information from an external knowledge source and adds it to the prompt so the model answers from current or private data.
- **b.** Retrains the foundation model on your private documents so the knowledge becomes part of the model's weights.
- **c.** Increases the temperature parameter so the model generates more varied responses.
- **d.** Compresses a large model into a smaller one that runs faster and costs less.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ This is the definition of RAG: it grounds the model's answer in retrieved passages added to the prompt, without changing the model.
- **b** ❌ Retraining on your data describes fine-tuning or continuous pre-training, not RAG, which adds no training.
- **c** ❌ Adjusting temperature controls randomness of output; it has nothing to do with retrieving external knowledge.
- **d** ❌ Creating a smaller model from a larger one is model distillation, not RAG.

**The concept.** RAG grounds a foundation model's answer in information retrieved from an external source at query time.

**Why this is correct.** RAG searches a knowledge source for relevant passages and inserts them into the prompt as context, so the model answers from current or proprietary data instead of only its training. Option A captures this. The distractors describe fine-tuning (B), distillation (C), and an inference parameter (D), none of which retrieve external data.

**How to reason it out**

1. Recall that RAG adds retrieved context to the prompt rather than changing the model.
2. Match the phrase 'answer from current or private data' to RAG.
3. Eliminate options that describe training or unrelated settings.

> **Exam tip:** RAG retrieves relevant information and adds it to the prompt so the model answers from current or private data without retraining.

</details>

📖 Learn this topic: [Foundation Model Design: Selection, RAG, and Customization (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/foundation-model-design-rag-customization/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 11

*Applications of Foundation Models*

**Which AWS service is the managed offering for building a Retrieval Augmented Generation (RAG) solution?** Choose one.

- **a.** Amazon Comprehend
- **b.** Amazon Polly
- **c.** Amazon Bedrock Prompt Management
- **d.** Amazon Bedrock Knowledge Bases

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Amazon Comprehend performs natural-language analysis such as sentiment and entity detection, not managed RAG.
- **b** ❌ Amazon Polly converts text to speech and is unrelated to RAG.
- **c** ❌ Prompt Management stores and versions prompts; it does not retrieve external documents for grounding.
- **d** ✅ Amazon Bedrock Knowledge Bases is the managed RAG service; it handles chunking, embedding, storage, and retrieval for you.

**The concept.** Amazon Bedrock Knowledge Bases provides RAG as a managed service on AWS.

**Why this is correct.** You point Amazon Bedrock Knowledge Bases at your documents and it handles chunking, creating embeddings, storing them, retrieving relevant pieces at query time, and passing them to the model, so option A is correct. Prompt Management (B) versions prompts, Polly (C) is text-to-speech, and Comprehend (D) does language analysis, none of which is managed RAG.

**How to reason it out**

1. Identify the requirement as a managed RAG pipeline.
2. Recall that Amazon Bedrock Knowledge Bases fills that role on AWS.
3. Rule out services that do prompts, speech, or text analysis.

> **Exam tip:** Amazon Bedrock Knowledge Bases is the managed RAG service on AWS.

</details>

📖 Learn this topic: [Foundation Model Design: Selection, RAG, and Customization (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/foundation-model-design-rag-customization/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 12

*Applications of Foundation Models*

**A prompt gives the model only an instruction and the input, with no examples, and relies on the model's built-in knowledge. Which technique is this?** Choose one.

- **a.** Single-shot prompting
- **b.** Few-shot prompting
- **c.** Zero-shot prompting
- **d.** Chain-of-thought prompting

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Single-shot prompting includes exactly one example, not zero.
- **b** ❌ Few-shot prompting includes several examples, so it is not the no-example case.
- **c** ✅ Zero-shot prompting provides an instruction with no examples and relies on the model's existing knowledge.
- **d** ❌ Chain-of-thought asks the model to reason step by step; it is defined by reasoning, not by having zero examples.

**The concept.** Techniques differ by how many examples the prompt contains; zero examples is zero-shot.

**Why this is correct.** An instruction with no examples is zero-shot prompting, so A is correct. Few-shot (B) uses several examples, single-shot (C) uses one, and chain-of-thought (D) is about step-by-step reasoning.

**How to reason it out**

1. Count the examples in the described prompt: none.
2. Map zero examples to zero-shot prompting.
3. Eliminate the example-based and reasoning techniques.

> **Exam tip:** Zero-shot prompting gives an instruction with no examples.

</details>

📖 Learn this topic: [Prompt Engineering Techniques: Zero-Shot to Chain-of-Thought (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/prompt-engineering-techniques-aif/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 13

*Applications of Foundation Models*

**Which training element builds a foundation model's broad, general knowledge from scratch on massive datasets and is the most expensive and time-consuming step?** Choose one.

- **a.** Distillation
- **b.** Pre-training
- **c.** Prompt engineering
- **d.** Fine-tuning

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Distillation transfers knowledge from a large model into a smaller one; it does not create broad knowledge from scratch.
- **b** ✅ Pre-training teaches the model language and general knowledge from the ground up on huge datasets, which makes it the most costly and time-consuming step.
- **c** ❌ Prompt engineering only changes the wording of a request and does not train the model at all.
- **d** ❌ Fine-tuning adapts an already pre-trained model to a specific task; it does not build general knowledge from scratch and costs far less.

**The concept.** The four training elements sit on a cost-and-effort spectrum, with pre-training at the top.

**Why this is correct.** Pre-training builds general capability from nothing on enormous datasets, so it is the slowest and most expensive element. Fine-tuning and distillation both start from an existing pre-trained model, and prompt engineering does no training, so none of them match 'broad knowledge from scratch.'

**How to reason it out**

1. Match the phrase 'broad knowledge from scratch' to a training element.
2. Recall that pre-training starts from nothing on massive data and is the costliest step.
3. Eliminate options that reuse an existing model or do no training.

> **Exam tip:** 'Build broad knowledge from the ground up' on massive data signals pre-training, the most expensive step.

</details>

📖 Learn this topic: [Training and Fine-Tuning Foundation Models](https://www.savemycert.com/revision/aws-ai-practitioner/foundation-model-training-fine-tuning/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 14

*Applications of Foundation Models*

**Which metric is the standard choice for evaluating the quality of text summarization?** Choose one.

- **a.** ROUGE
- **b.** Task completion rate
- **c.** BLEU
- **d.** Cost per interaction

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ ROUGE measures how much a generated summary overlaps with a reference summary, making it the go-to metric for summarization quality.
- **b** ❌ Task completion rate is a business-objective alignment metric for applications, not a text-quality metric for summaries.
- **c** ❌ BLEU targets machine-translation quality by comparing to reference translations, not summaries.
- **d** ❌ Cost per interaction measures spend per request, not summarization quality.

**The concept.** Each generative metric maps to a specific task; ROUGE maps to summarization.

**Why this is correct.** ROUGE checks overlap with a reference summary, so it is the standard summarization metric. BLEU is for translation, while task completion rate and cost per interaction measure application outcomes and spend.

**How to reason it out**

1. Match 'summarization quality' to a metric.
2. Recall that ROUGE measures overlap with a reference summary.
3. Eliminate translation and business-alignment metrics.

> **Exam tip:** 'Evaluate a summarizer' signals ROUGE.

</details>

📖 Learn this topic: [Evaluating Foundation Model Performance](https://www.savemycert.com/revision/aws-ai-practitioner/evaluating-foundation-model-performance/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 15

*Guidelines for Responsible AI*

**A responsible-AI review flags that a chatbot sometimes states false information as if it were fact. Which feature of responsible AI is most directly concerned with outputs being accurate and factually grounded?** Choose one.

- **a.** Robustness
- **b.** Fairness
- **c.** Inclusivity
- **d.** Veracity

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Robustness is about performing reliably on noisy or unexpected inputs, not about factual accuracy.
- **b** ❌ Fairness is about equitable treatment of individuals and groups, not about whether a statement is factually true.
- **c** ❌ Inclusivity is about serving a wide range of people well, not about truthfulness of outputs.
- **d** ✅ Veracity, or truthfulness, is the responsible-AI feature about outputs being accurate and factually grounded rather than fabricated.

**The concept.** Veracity (truthfulness) is the responsible-AI feature about factual accuracy of outputs.

**Why this is correct.** A model stating false information describes a truthfulness failure, which maps to veracity. Robustness (reliability under bad inputs), inclusivity (serving diverse people), and fairness (equitable treatment) are separate features that do not describe factual accuracy.

**How to reason it out**

1. Identify the symptom: the model produces false statements presented as fact.
2. Match the symptom to the feature about accurate, factually grounded output.
3. That feature is veracity, also called truthfulness.

> **Exam tip:** Veracity, or truthfulness, is the responsible-AI feature about outputs being factually accurate.

</details>

📖 Learn this topic: [Responsible AI: Bias, Fairness, and Amazon Bedrock Guardrails](https://www.savemycert.com/revision/aws-ai-practitioner/responsible-ai-bias-fairness-guardrails/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 16

*Guidelines for Responsible AI*

**In AWS responsible-AI terminology, what is the difference between bias and fairness?** Choose one.

- **a.** Bias and fairness are two names for the same measurement.
- **b.** Bias is the goal to aim for and fairness is the error to remove.
- **c.** Bias is a systematic error that unfairly favors or disfavors certain groups, and fairness is the goal of treating groups equitably.
- **d.** Bias applies only to data and fairness applies only to hardware.

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ They are distinct: one names a problem and the other names the outcome you want.
- **b** ❌ This reverses the two: bias is the flaw, not the goal, and fairness is the goal, not an error.
- **c** ✅ Bias is the flaw and fairness is the result you reach by removing that flaw.
- **d** ❌ Neither is limited this way; both describe model behavior toward people and outcomes.

**The concept.** Bias is the systematic error; fairness is the equitable outcome you reach by removing it.

**Why this is correct.** AWS frames bias as a systematic error that skews results for or against groups, usually from skewed data, while fairness is the goal of equitable treatment. The other options reverse the pair, equate them, or invent scope limits that do not exist.

**How to reason it out**

1. Define bias: a systematic, unfair error favoring or disfavoring groups.
2. Define fairness: the goal of treating individuals and groups equitably.
3. Relate them: remove bias to achieve fairness.

> **Exam tip:** Bias is the flaw; fairness is the goal reached by removing it.

</details>

📖 Learn this topic: [Responsible AI: Bias, Fairness, and Amazon Bedrock Guardrails](https://www.savemycert.com/revision/aws-ai-practitioner/responsible-ai-bias-fairness-guardrails/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 17

*Guidelines for Responsible AI*

**In responsible AI, what does transparency refer to?** Choose one.

- **a.** The cost of running the model in production
- **b.** Understanding how a model works and was built, including its data, design, performance, and limitations
- **c.** The speed at which a model returns a result
- **d.** Understanding why a model produced one specific prediction

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Operating cost is unrelated to how understandable the model is.
- **b** ✅ Transparency is about the model as a whole: how it works, how it was built, and where its limits are.
- **c** ❌ Latency is a performance measure, not transparency.
- **d** ❌ That describes explainability, which focuses on a single output, not the model overall.

**The concept.** Transparency is understanding how a model as a whole works and was built.

**Why this is correct.** Transparency covers the model's data, design, performance, and limitations, which matches option A. Understanding a single prediction is explainability, and speed and cost are unrelated operational metrics.

**How to reason it out**

1. Recall that transparency is about the whole model.
2. It covers how the model works and was built.
3. Select the option describing data, design, performance, and limitations.

> **Exam tip:** Transparency = understanding how a model works and was built overall.

</details>

📖 Learn this topic: [Transparent and Explainable AI Models: Model Cards and Tradeoffs](https://www.savemycert.com/revision/aws-ai-practitioner/transparent-explainable-ai-models/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 18

*Security, Compliance, and Governance for AI Solutions*

**Under the AWS shared responsibility model, which of the following is the customer responsible for when running a generative AI application on a managed AWS service?** Choose one.

- **a.** Securing the data, access controls, and configuration of the workload
- **b.** Maintaining the physical security of the AWS data centers
- **c.** Managing the managed service's underlying operating system and hypervisor
- **d.** Patching the physical servers that host the foundation model

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The customer always owns security in the cloud: their data, who can access it, and how services are configured.
- **b** ❌ Physical data center security is AWS's responsibility for security of the cloud.
- **c** ❌ For managed services AWS operates the underlying compute layers, including the operating system and hypervisor.
- **d** ❌ AWS secures the underlying infrastructure and hardware, not the customer.

**The concept.** The shared responsibility model splits security into AWS's part (security of the cloud) and the customer's part (security in the cloud).

**Why this is correct.** The customer secures their data, access, and configuration. Patching hardware, physical data center security, and the managed operating system all fall to AWS as security of the cloud, so those options are wrong.

**How to reason it out**

1. Recall the split: AWS secures the cloud, you secure in the cloud.
2. Place each option on the correct side of the line.
3. Data, access, and configuration are the customer's half.

> **Exam tip:** For AI workloads, you secure your data, access, and configuration while AWS secures the infrastructure.

</details>

📖 Learn this topic: [Securing AI Systems on AWS: IAM, Encryption, Guardrails, and Grounding](https://www.savemycert.com/revision/aws-ai-practitioner/securing-ai-systems-aws/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 19

*Security, Compliance, and Governance for AI Solutions*

**Before fine-tuning a model, a team wants to scan its Amazon S3 training data to find personally identifiable information (PII) that should be removed. Which AWS service is designed for this?** Choose one.

- **a.** Amazon Inspector
- **b.** Amazon Macie
- **c.** AWS Key Management Service (KMS)
- **d.** AWS PrivateLink

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Inspector scans workloads for software vulnerabilities, not for sensitive data in storage.
- **b** ✅ Macie uses machine learning to discover and protect sensitive data such as PII stored in Amazon S3.
- **c** ❌ KMS manages encryption keys; it does not locate PII within a dataset.
- **d** ❌ PrivateLink provides private network connectivity, not sensitive-data discovery.

**The concept.** Amazon Macie discovers and protects sensitive data, such as PII, in Amazon S3.

**Why this is correct.** Finding PII in training data is Macie's core purpose. Inspector finds vulnerabilities, KMS handles keys, and PrivateLink handles private connectivity, so none of them locate sensitive data.

**How to reason it out**

1. Identify the goal: find PII inside S3 training data.
2. Match the goal to the sensitive-data discovery service.
3. That service is Amazon Macie.

> **Exam tip:** The trigger phrase find PII or sensitive data in training data points to Amazon Macie.

</details>

📖 Learn this topic: [Securing AI Systems on AWS: IAM, Encryption, Guardrails, and Grounding](https://www.savemycert.com/revision/aws-ai-practitioner/securing-ai-systems-aws/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 20

*Security, Compliance, and Governance for AI Solutions*

**A governance team wants to track how AWS resources are configured over time and be alerted when a resource drifts out of compliance with their rules. Which AWS service is designed for this?** Choose one.

- **a.** AWS CloudTrail
- **b.** AWS Config
- **c.** AWS Artifact
- **d.** Amazon Inspector

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ CloudTrail records API actions taken, not the ongoing configuration state of resources.
- **b** ✅ AWS Config records resource configuration over time and evaluates resources against rules to flag non-compliance.
- **c** ❌ Artifact is a portal to download AWS's compliance reports, not a configuration tracker.
- **d** ❌ Inspector scans workloads for software vulnerabilities, not configuration compliance.

**The concept.** AWS Config tracks resource configuration and compliance state over time.

**Why this is correct.** Tracking configuration and flagging drift is Config's purpose. CloudTrail records actions, Inspector finds vulnerabilities, and Artifact provides AWS's reports, so none track configuration state.

**How to reason it out**

1. Identify the goal: track configuration and compliance over time.
2. Match it to the service that records resource state.
3. That service is AWS Config.

> **Exam tip:** Track resource configuration and compliance over time with AWS Config.

</details>

📖 Learn this topic: [AI Governance and Compliance on AWS: Config, CloudTrail, and Audit Manager](https://www.savemycert.com/revision/aws-ai-practitioner/ai-governance-compliance-aws/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

[← Back to the AIF-C01 study guide](README.md)
