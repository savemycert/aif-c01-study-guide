# AIF-C01 Sample Questions with Answers

20 worked practice questions for the **AWS Certified AI Practitioner (AIF-C01)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [AIF-C01 practice questions](https://www.savemycert.com/practice/aws-ai-practitioner/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide) on SaveMyCert.

## Question 1

*Fundamentals of AI and ML*

**A finance team's expense-approval tool applies a fixed set of hand-written if-then rules to each claim and never changes its behavior based on past data. How should this tool be classified?** Choose one.

- **a.** It is deep learning but not machine learning.
- **b.** It is neither AI nor machine learning.
- **c.** It is machine learning but not AI.
- **d.** It is AI but not machine learning.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Deep learning is a subset of ML built on multi-layer neural networks, so nothing can be deep learning without being ML; the tool uses no neural network either.
- **b** ❌ AI is the broadest field and includes rule-based systems that mimic human decision making, so a rules engine still counts as AI.
- **c** ❌ Machine learning learns patterns from data; this tool only follows hand-written rules, so it is not ML.
- **d** ✅ Rule-based systems sit inside the broad AI circle, but because the tool does not learn from data it falls outside ML.

**The concept.** AI, ML, and deep learning nest from broadest to narrowest, and AI also includes systems that do not learn.

**Why this is correct.** AI covers any technique that lets a machine mimic human intelligence, including hand-written rule engines. Machine learning is the subset that learns patterns from data, and deep learning is the subset of ML that uses multi-layer neural networks. A tool that only applies fixed rules is therefore AI but not ML. Calling it neither AI nor ML is the tempting mistake: it treats AI as if it meant only learning systems.

**How to reason it out**

1. Ask whether the system learns from data or only follows rules it was given.
2. Recall that AI is the widest circle and includes rule-based systems.
3. Place ML inside AI and deep learning inside ML, so a non-learning system can be AI without being ML.

> **Exam tip:** AI contains ML, ML contains deep learning, and rule-based systems are AI without being ML.

</details>

📖 Learn this topic: [AI vs ML vs Deep Learning: Core AIF-C01 Concepts and Terminology](https://www.savemycert.com/revision/aws-ai-practitioner/ai-ml-concepts-terminology/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 2

*Fundamentals of AI and ML*

**A company builds two assistants on the same foundation model. The first answers each question it is given. The second breaks a request such as 'arrange a team offsite' into steps, calls a calendar API and a booking API, remembers earlier results, and checks each outcome before continuing. Which term best describes the second assistant?** Choose one.

- **a.** A reinforcement learning system
- **b.** A retrieval-augmented generation system
- **c.** An agentic AI system
- **d.** A multimodal generative AI system

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Reinforcement learning is a way of training a model from rewards in an environment; the assistant here is not being trained, it is planning and acting at run time.
- **b** ❌ RAG retrieves documents to ground a single answer; it does not plan steps or take actions through external APIs.
- **c** ✅ It uses a generative model as its reasoning engine and adds planning, memory, and tool calls to take multi-step actions toward a goal, which is what defines agentic AI.
- **d** ❌ Multimodal means a model handles more than one input or output type, such as text and images; it says nothing about planning or calling tools.

**The concept.** Agentic AI is generative AI that plans, keeps memory, and uses tools to act toward a goal over multiple steps.

**Why this is correct.** Both assistants use the same foundation model, so what separates the second one is behavior: it decomposes a goal, calls external tools, carries results forward, and checks progress. That plan-act-observe loop is agentic AI. Reinforcement learning is tempting because the assistant 'checks outcomes', but RL describes how a model is trained, not how a deployed assistant acts. RAG adds retrieved knowledge to one response and multimodal describes input/output types, neither of which involves taking actions.

**How to reason it out**

1. Note that the underlying model is the same, so the difference is in how the system behaves.
2. Spot the signals: multi-step planning, tool calls, memory, and checking results.
3. Match a generative model that plans and acts with tools to agentic AI.
4. Rule out terms that describe training methods, grounding, or data types.

> **Exam tip:** GenAI answers; agentic AI plans and acts with tools toward a goal.

</details>

📖 Learn this topic: [AI vs ML vs Deep Learning: Core AIF-C01 Concepts and Terminology](https://www.savemycert.com/revision/aws-ai-practitioner/ai-ml-concepts-terminology/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 3

*Fundamentals of AI and ML*

**A finance team must add sales tax to every invoice. Each amount is fully determined by published rates and rules, and auditors accept no deviation from them. Why is a machine learning model a poor choice for this calculation?** Choose one.

- **a.** Invoice data is tabular, and ML techniques are suited mainly to images, audio and text.
- **b.** Tax amounts are numeric, so the task would need clustering, which returns no amounts.
- **c.** The task would need a foundation model, and those are too costly to run on every invoice.
- **d.** A model outputs a probable value learned from past examples, not a guaranteed result.

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Tabular data is one of the most common inputs to traditional ML (regression, classification), so data type is not the problem.
- **b** ❌ Predicting a number would be regression, not clustering; but the real point is that no prediction is wanted when a rule gives the exact answer.
- **c** ❌ Nothing about tax calculation calls for a foundation model; the issue is that any model, small or large, only predicts.
- **d** ✅ Correct. ML generalises from examples and returns its best estimate; when the right amount is fixed by rules and must never deviate, a deterministic calculation is the right tool.

**The concept.** AI/ML gives probabilistic predictions, so it is the wrong tool when a specific, exact outcome is required.

**Why this is correct.** Sales tax is defined completely by published rates and rules, so conventional code computes the one correct amount every time. A model would only approximate that rule from examples and could be wrong on some invoices, which the auditors forbid. The distractors blame the data type, cost of foundation models, or the wrong technique, but those are not why ML fails here.

**How to reason it out**

1. Ask whether the output is fully defined by known rules.
2. Ask whether any deviation from the exact result is acceptable.
3. If the rule exists and no deviation is allowed, use deterministic code, not a predictive model.

> **Exam tip:** When a rule already defines the one correct answer, write the rule; ML only predicts.

</details>

📖 Learn this topic: [Practical AI Use Cases and the AWS AI Service Catalog (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/ai-ml-use-cases-aws-services/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 4

*Fundamentals of AI and ML*

**A data science team is planning its first machine learning project and wants to follow the standard development lifecycle. Which sequence lists the pipeline stages in the correct order?** Choose one.

- **a.** Data collection, model training, data preparation, deployment, evaluation and tuning, monitoring
- **b.** Data preparation, data collection, model training, deployment, evaluation and tuning, monitoring
- **c.** Data preparation, data collection, model training, evaluation and tuning, monitoring, deployment
- **d.** Data collection, data preparation, model training, evaluation and tuning, deployment, monitoring

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Training learns from prepared data, so preparation must come first; and evaluation belongs before deployment so a weak model is caught before users see it.
- **b** ❌ Two dependencies break: data must be gathered before it can be cleaned and shaped, and a model is evaluated and tuned before it serves live traffic, not after.
- **c** ❌ Preparation cannot precede collection, and monitoring watches a model that is already live, so it cannot come before deployment.
- **d** ✅ Each stage consumes the output of the one before: gather data, prepare it, train, test and tune, deploy, then watch the live model.

**The concept.** The AI/ML pipeline runs through ordered stages because each stage consumes the output of the one before it, and monitoring loops back into retraining.

**Why this is correct.** The standard flow is collect, prepare, train, evaluate and tune, deploy, monitor (then retrain). Each wrong sequence breaks two dependencies: preparing data that has not been collected, training before the data is prepared, deploying before evaluation, or monitoring before anything is live. Check each stage against the one it depends on rather than looking for the most familiar-looking list.

**How to reason it out**

1. Anchor the start: data must be collected before it can be prepared.
2. Place training after preparation, because the model learns from the prepared data.
3. Put evaluation and tuning before deployment, since a model is tested before it serves live traffic.
4. Finish with monitoring, which watches the deployed model and triggers retraining.

> **Exam tip:** Collect, prepare, train, evaluate, deploy, monitor, then retrain: test before you ship, watch after you ship.

</details>

📖 Learn this topic: [The AI/ML Development Lifecycle & MLOps: Pipeline, Models & Metrics](https://www.savemycert.com/revision/aws-ai-practitioner/ai-ml-development-lifecycle-mlops/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 5

*Fundamentals of GenAI*

**A developer reads that a model accepts up to 200,000 tokens in one request. In generative AI, what is a token?** Choose one.

- **a.** A section of a long document that is split off and stored for later retrieval.
- **b.** A signed credential that an application sends to authenticate each call to a model API.
- **c.** A small unit of text, such as a word or part of a word, that a model processes.
- **d.** A list of numbers that represents the meaning of a sentence or a whole document.

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A section of a split document is a chunk. Chunks are far larger than tokens and are created by the application, not the model.
- **b** ❌ An API or access token is a security credential. It shares the word but is not the unit of text a model works with.
- **c** ✅ Correct. Language models break text into tokens (words, word pieces, punctuation) and both read and generate sequences of them.
- **d** ❌ This describes an embedding (expressed as a vector), not a token.

**The concept.** A token is the small unit of text, often a word, part of a word or a punctuation mark, that a language model reads and generates.

**Why this is correct.** Models do not read whole documents or single letters; they read and produce sequences of tokens, and limits such as the context window are counted in tokens. A list of numbers representing meaning is an embedding, a signed credential is an API access token (a security term that only shares the name), and a section split from a long document is a chunk.

**How to reason it out**

1. Notice that the request limit is expressed in tokens, so a token is a unit of text the model processes.
2. Recall that a token is roughly a word or word piece, about four characters of English.
3. Separate it from embeddings (meaning as numbers), chunks (document sections) and API credentials.

> **Exam tip:** A token is the small unit of text a model reads and generates; context windows and bills are counted in tokens.

</details>

📖 Learn this topic: [Generative AI Concepts: Tokens, Embeddings, and Foundation Models (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/generative-ai-concepts-tokens-embeddings/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 6

*Fundamentals of GenAI*

**A company wants to make a 200-page product manual searchable by a generative AI application. It first splits the manual into smaller sections of a few paragraphs each. What is this practice called?** Choose one.

- **a.** Chunking
- **b.** Fine-tuning
- **c.** Embedding
- **d.** Tokenizing

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Chunking splits a large document into smaller, manageable pieces for processing or retrieval.
- **b** ❌ Fine-tuning further trains a model on task-specific data; it does not divide a document.
- **c** ❌ Embedding turns content into numbers that capture meaning; it does not split a document into sections.
- **d** ❌ Tokenizing breaks text into the tiny units a model reads, not a document into paragraph-sized sections.

**The concept.** Chunking means dividing a large document into smaller pieces so an application can store, search and retrieve the relevant parts.

**Why this is correct.** A 200-page manual does not fit in one context window, so the application splits it into paragraph-sized sections and later pulls only the relevant ones into a prompt. That is chunking. Tokenizing also splits text, but into tiny word-level units that the model reads; fine-tuning further trains a model; and embedding converts each piece into numbers that capture its meaning, which usually happens after chunking.

**How to reason it out**

1. Notice what is being split: a whole document into sections of a few paragraphs.
2. Match document-level splitting for retrieval to chunking.
3. Separate it from tokenizing (word-level units), embedding (numbers for meaning) and fine-tuning (training).

> **Exam tip:** Chunking splits a large document into sections an application can handle; tokenizing splits text into the units a model reads.

</details>

📖 Learn this topic: [Generative AI Concepts: Tokens, Embeddings, and Foundation Models (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/generative-ai-concepts-tokens-embeddings/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 7

*Fundamentals of GenAI*

**A company uses one foundation model to summarize contracts, draft marketing emails, and answer employee questions. Each new job needs only a different prompt rather than a separate system. Which advantage of generative AI does this show?** Choose one.

- **a.** Adaptability
- **b.** Responsiveness
- **c.** Conversational capability
- **d.** Accuracy

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. One model covering summarizing, drafting and answering, switched by the prompt alone, is adaptability.
- **b** ❌ Responsiveness is about how quickly the model returns output, not about one model covering many different jobs.
- **c** ❌ Conversational capability is natural back-and-forth dialogue; the scenario is about many task types, not dialogue.
- **d** ❌ Accuracy is a business metric for how often output is correct; it says nothing about reusing one model across tasks.

**The concept.** Adaptability is the GenAI advantage that one foundation model can perform many different tasks when given a different prompt.

**Why this is correct.** The deciding detail is that each new job needs only a new prompt, not a new system. That is adaptability: a foundation model learned broad patterns, so it can be pointed at summarizing, drafting or answering without task-specific training. Responsiveness and conversational capability are real advantages but describe speed and dialogue, and accuracy is a metric rather than an advantage.

**How to reason it out**

1. Notice that several unrelated tasks run on the same model.
2. Notice that switching tasks only changes the prompt.
3. Match one model, many tasks, to adaptability.
4. Check the other advantages: speed is responsiveness, dialogue is conversational capability.

> **Exam tip:** One model, many tasks, just a new prompt: that is adaptability.

</details>

📖 Learn this topic: [Generative AI Capabilities and Limitations for Business (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/generative-ai-capabilities-limitations/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 8

*Fundamentals of GenAI*

**A development team wants to call foundation models from several providers through a single API. It does not want to choose instance types, deploy model endpoints, or manage any servers. Which AWS service best fits this need?** Choose one.

- **a.** Amazon SageMaker AI
- **b.** Amazon SageMaker JumpStart
- **c.** Amazon Bedrock
- **d.** Amazon Bedrock AgentCore

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ SageMaker AI can host foundation models, but you choose instance types and manage the endpoints yourself, which the team wants to avoid.
- **b** ❌ JumpStart offers pre-trained models, but you deploy each one to a SageMaker endpoint on instances you select, which is the work the team wants to avoid.
- **c** ✅ Bedrock is fully managed and serverless and serves foundation models from Amazon and other providers through one API, with no endpoints or instances to manage.
- **d** ❌ AgentCore provides managed services to deploy and operate AI agents; it is not the API that serves foundation models from multiple providers.

**The concept.** Amazon Bedrock is the managed, serverless path to foundation models on AWS.

**Why this is correct.** The deciding requirements are several providers, one API and nothing to deploy or size. Bedrock meets all three: AWS runs the model infrastructure and you call models from Amazon, Anthropic, Meta, Mistral AI and others through the same API. SageMaker AI and JumpStart can also give access to foundation models, but both deploy the model to an endpoint whose instances you choose and run. AgentCore runs agents rather than serving models.

**How to reason it out**

1. List the requirements: multiple providers, one API, no endpoints or servers.
2. Rule out options that deploy models to endpoints you size and run (SageMaker AI, JumpStart).
3. Rule out the agent runtime, which is not a model-access API.
4. Choose the serverless, multi-provider service: Amazon Bedrock.

> **Exam tip:** Call many providers' models with nothing to deploy: Amazon Bedrock. Deploy and host a model yourself: SageMaker AI or JumpStart.

</details>

📖 Learn this topic: [AWS Infrastructure and Services for Building GenAI Applications](https://www.savemycert.com/revision/aws-ai-practitioner/aws-genai-services-bedrock-sagemaker/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 9

*Fundamentals of GenAI*

**Which statement best describes an embedding in generative AI?** Choose one.

- **a.** A ranked list of the documents that a keyword search index returns for a user's query.
- **b.** A numerical representation of content in which similar meanings get similar values.
- **c.** The small units of text that a language model reads and writes one at a time.
- **d.** The maximum number of tokens that a model can consider within a single request.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Keyword search results are matched on words, not meaning, and are not an embedding.
- **b** ✅ Correct. An embedding encodes the meaning of a word, sentence or document as numbers, so similar meanings land close together.
- **c** ❌ Those are tokens. An embedding is produced from content, it is not the text units themselves.
- **d** ❌ That is the context window, a size limit, not a representation of meaning.

**The concept.** An embedding is a numerical representation of a piece of content, produced by a model so that content with similar meaning gets similar numbers.

**Why this is correct.** Embeddings let applications compare meaning by comparing numbers, which is what powers semantic search and recommendations. Tokens are the text units a model processes, the context window is the token limit of a request, and a ranked keyword-search result list is matched on words rather than meaning.

**How to reason it out**

1. Look for the description that turns meaning into numbers.
2. Recall that similar meanings produce similar embeddings, expressed as vectors.
3. Eliminate tokens, the context window and keyword search results as different concepts.

> **Exam tip:** An embedding encodes meaning as numbers, so similar meanings map to similar values.

</details>

📖 Learn this topic: [Generative AI Concepts: Tokens, Embeddings, and Foundation Models (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/generative-ai-concepts-tokens-embeddings/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 10

*Applications of Foundation Models*

**A team reads that Retrieval Augmented Generation (RAG) could improve its chatbot's answers. What does RAG do when the foundation model receives a question?** Choose one.

- **a.** Searches a knowledge source for relevant passages and adds them to the prompt before the model responds.
- **b.** Builds a smaller copy of the model that runs faster and costs less to serve for each request.
- **c.** Changes the sampling settings so the model chooses words more freely and gives more varied answers.
- **d.** Further trains the model on your documents so their content is stored in the model's weights.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ This is RAG: relevant passages are retrieved at query time and passed to the model as context, so the model itself is unchanged.
- **b** ❌ Producing a smaller model that imitates a larger one is model distillation, which reduces inference cost but adds no new knowledge.
- **c** ❌ Sampling settings such as temperature control randomness; they do not bring any outside information into the answer.
- **d** ❌ Training the model on your documents is fine-tuning or continuous pre-training. RAG involves no training step.

**The concept.** Retrieval Augmented Generation (RAG) retrieves relevant information from an external source at query time and adds it to the prompt.

**Why this is correct.** RAG works in front of the model: the question is used to search a knowledge source, the most relevant passages are inserted into the prompt, and the model answers from them. Nothing about the model changes. Training the model on documents is fine-tuning, building a smaller imitation model is distillation, and changing sampling settings is an inference parameter, so none of those retrieve anything.

**How to reason it out**

1. Recall that 'retrieval' happens at question time, not training time.
2. Recognise that the retrieved passages travel to the model inside the prompt.
3. Rule out descriptions of fine-tuning, distillation and temperature.

> **Exam tip:** RAG = retrieve relevant passages, add them to the prompt, generate; the model's weights never change.

</details>

📖 Learn this topic: [Foundation Model Design: Selection, RAG, and Customization (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/foundation-model-design-rag-customization/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 11

*Applications of Foundation Models*

**A developer wants a foundation model in Amazon Bedrock to give answers grounded in company data, without writing code for chunking, embedding and retrieval. Which Amazon Bedrock capability provides this?** Choose one.

- **a.** Amazon Bedrock Model Evaluation
- **b.** Amazon Bedrock Guardrails
- **c.** Amazon Bedrock Prompt Management
- **d.** Amazon Bedrock Knowledge Bases

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Model Evaluation compares and scores model outputs; it does not connect a model to a data source.
- **b** ❌ Guardrails filters inputs and outputs and can check whether a response is grounded in supplied context, but it does not retrieve that context from company data.
- **c** ❌ Prompt Management stores and versions prompts. It does not ingest data or retrieve passages for the model.
- **d** ✅ Knowledge Bases is the managed RAG capability: it chunks and embeds a data source, stores the vectors, retrieves relevant passages and passes them to the model.

**The concept.** Amazon Bedrock Knowledge Bases is the managed way to build RAG on AWS.

**Why this is correct.** The need is RAG without building the pipeline yourself. Knowledge Bases handles ingestion, chunking, embedding, vector storage and retrieval, then supplies the retrieved passages to the model. Guardrails is the tempting near-miss because of the word 'grounded', but it checks or filters responses rather than fetching data; Prompt Management and Model Evaluation manage prompts and measure output quality.

**How to reason it out**

1. Identify the need: answers from company data with no custom retrieval code.
2. Map 'managed RAG' to Amazon Bedrock Knowledge Bases.
3. Separate retrieval (Knowledge Bases) from safety checks (Guardrails) and prompt or evaluation tooling.

> **Exam tip:** Managed RAG in Amazon Bedrock = Knowledge Bases; Guardrails checks answers, it does not fetch the data.

</details>

📖 Learn this topic: [Foundation Model Design: Selection, RAG, and Customization (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/foundation-model-design-rag-customization/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 12

*Applications of Foundation Models*

**A developer sends a model the line "Classify this review as positive or negative," followed by the review text. The request contains no sample reviews with labels. Which prompt engineering technique is this?** Choose one.

- **a.** Single-shot prompting
- **b.** Few-shot prompting
- **c.** Zero-shot prompting
- **d.** Chain-of-thought prompting

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Single-shot prompting includes exactly one labeled sample; this request includes zero.
- **b** ❌ Few-shot prompting places several labeled samples before the task; this request has none.
- **c** ✅ Correct. An instruction plus the input, with no demonstrations, relies on the model's existing knowledge: that is zero-shot prompting.
- **d** ❌ Chain-of-thought asks the model to reason step by step; nothing in the request asks for reasoning.

**The concept.** Zero-shot, single-shot and few-shot prompting differ by how many examples the prompt contains; zero-shot contains none.

**Why this is correct.** The deciding detail is that the request holds an instruction and the review but no labeled samples. With no demonstrations, the model must rely on what it already learned, which defines zero-shot prompting. Single-shot and few-shot are tempting because the task is classification, a common few-shot use, but they require one or several samples in the prompt. Chain-of-thought is defined by asking for reasoning, which this request does not do.

**How to reason it out**

1. Count the labeled samples in the request: none.
2. Map zero samples to zero-shot prompting.
3. Check that the request does not ask for step-by-step reasoning, ruling out chain-of-thought.

> **Exam tip:** No examples in the prompt, only the instruction and input: zero-shot prompting.

</details>

📖 Learn this topic: [Prompt Engineering Techniques: Zero-Shot to Chain-of-Thought (AIF-C01)](https://www.savemycert.com/revision/aws-ai-practitioner/prompt-engineering-techniques-aif/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 13

*Applications of Foundation Models*

**Which element of foundation model training builds the model's broad, general knowledge from scratch on massive datasets and is usually the most expensive and time-consuming step?** Choose one.

- **a.** Continued pre-training
- **b.** Pre-training
- **c.** Fine-tuning
- **d.** Distillation

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Continued pre-training also uses unlabeled data, but it extends an existing pre-trained model with more domain text rather than starting from scratch.
- **b** ✅ Correct. Pre-training starts from randomly initialized weights and learns language and general knowledge from huge unlabeled datasets, which makes it the costliest and slowest step.
- **c** ❌ Fine-tuning starts from a model that is already pre-trained and adapts it with a much smaller labeled dataset; it does not build general knowledge from scratch.
- **d** ❌ Distillation trains a smaller student model to imitate a larger teacher that already exists; the broad knowledge came from the teacher, not from distillation.

**The concept.** The four training elements differ in their starting point and cost; only pre-training starts from nothing.

**Why this is correct.** The deciding words are 'from scratch'. Pre-training is the only element that begins without a capable model and learns general knowledge from massive unlabeled data, so it needs the most compute and time. Continued pre-training is the tempting near-twin because it also trains on unlabeled text, but it extends a model that was already pre-trained. Fine-tuning and distillation both start from an existing model as well.

**How to reason it out**

1. Find the deciding phrase: broad knowledge built from scratch.
2. Ask which element starts without an existing capable model.
3. Separate pre-training from continued pre-training, which extends an existing model.
4. Pre-training is the most expensive element of all.

> **Exam tip:** From scratch on massive data = pre-training; extending an existing model with more unlabeled text = continued pre-training.

</details>

📖 Learn this topic: [Training and Fine-Tuning Foundation Models](https://www.savemycert.com/revision/aws-ai-practitioner/foundation-model-training-fine-tuning/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 14

*Applications of Foundation Models*

**Which metric is the standard choice for evaluating the quality of text summarization?** Choose one.

- **a.** ROUGE
- **b.** BLEU
- **c.** Task completion rate
- **d.** Cost per interaction

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ ROUGE measures how much a generated summary overlaps with a reference summary, making it the go-to metric for summarization quality.
- **b** ❌ BLEU targets machine-translation quality by comparing to reference translations, not summaries.
- **c** ❌ Task completion rate is a business-objective alignment metric for applications, not a text-quality metric for summaries.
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

- **a.** Inclusivity
- **b.** Fairness
- **c.** Robustness
- **d.** Veracity

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Inclusivity is about serving a wide range of people well, not about truthfulness of outputs.
- **b** ❌ Fairness is about equitable treatment of individuals and groups, not about whether a statement is factually true.
- **c** ❌ Robustness is about performing reliably on noisy or unexpected inputs, not about factual accuracy.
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

- **a.** Bias is a systematic error of stating false facts; fairness is keeping outputs grounded in sources.
- **b.** Bias is a systematic error shared equally by the groups; fairness is equal accuracy on the training records.
- **c.** Bias is a systematic error that skews results for some groups; fairness is equitable treatment of groups.
- **d.** Bias is a systematic error on noisy or adversarial inputs; fairness is steady output under those inputs.

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Stating falsehoods as fact is a veracity (truthfulness) failure, and grounding outputs is about veracity, not fairness.
- **b** ❌ An error shared equally by the groups is not what bias means here; bias skews results for some groups, and fairness means equitable treatment of people, not equal accuracy on the training records.
- **c** ✅ Bias is the flaw (a systematic error that unfairly favors or disfavors certain groups) and fairness is the goal of treating individuals and groups equitably.
- **d** ❌ Reliability under noisy or adversarial input describes robustness, not bias or fairness.

**The concept.** Bias is the flaw; fairness is the goal reached by removing it.

**Why this is correct.** AWS describes bias as a systematic error that makes a model favor or disfavor certain groups, usually learned from skewed data, and fairness as equitable treatment of individuals and groups. An error shared equally by the groups is not group bias, and accuracy on the training records says nothing about equitable treatment. The other two definitions describe robustness and veracity, which are separate responsible-AI features.

**How to reason it out**

1. Recall which term names a problem and which names an outcome you want.
2. Bias is an error that skews results for some groups, not all equally; fairness is equitable treatment.
3. Reject definitions that actually describe robustness (noisy inputs) or veracity (false statements).

> **Exam tip:** Bias is the flaw, fairness is the goal.

</details>

📖 Learn this topic: [Responsible AI: Bias, Fairness, and Amazon Bedrock Guardrails](https://www.savemycert.com/revision/aws-ai-practitioner/responsible-ai-bias-fairness-guardrails/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 17

*Guidelines for Responsible AI*

**In responsible AI, which description matches what it means for a model to be transparent?** Choose one.

- **a.** People can see that the model returns consistent answers when its inputs are slightly altered
- **b.** People can see how the model was built, what data trained it and where it falls short
- **c.** People can see that the model gives similar outcomes to applicants from different groups
- **d.** People can see which input values drove one particular prediction the model returned

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Consistent behaviour under small input changes is robustness, a separate responsible-AI property.
- **b** ✅ Transparency is about the model as a whole: its design, its training data, how well it performs and its known limitations.
- **c** ❌ Similar outcomes across demographic groups describes fairness, not transparency.
- **d** ❌ That is explainability, which is about a single output rather than the model as a whole.

**The concept.** Transparency is understanding how a model as a whole works and was built.

**Why this is correct.** A transparent model is one whose design, training data, performance and limitations are documented and open to inspection. Seeing which inputs drove one prediction is explainability, a per-output view; consistency under altered inputs is robustness; and similar outcomes across groups is fairness. All four are responsible-AI properties, which is why they are easy to confuse.

**How to reason it out**

1. Ask whether the description is about the whole model or about one output.
2. Whole-model understanding of design, data and limits is transparency.
3. Separate it from explainability (one output), robustness (stability) and fairness (group outcomes).

> **Exam tip:** Transparency = how the whole model was built and where it falls short.

</details>

📖 Learn this topic: [Transparent and Explainable AI Models: Model Cards and Tradeoffs](https://www.savemycert.com/revision/aws-ai-practitioner/transparent-explainable-ai-models/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 18

*Security, Compliance, and Governance for AI Solutions*

**A retailer builds a customer-service chatbot on Amazon Bedrock. Under the AWS shared responsibility model, which task stays with the retailer rather than AWS?** Choose one.

- **a.** Classifying and protecting the customer data in prompts
- **b.** Patching the hosts that serve the foundation model
- **c.** Updating the operating system beneath the Bedrock service
- **d.** Physically securing the data centers that run Bedrock

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. What data the retailer sends to the model, and how it is classified and protected, is customer data: security in the cloud.
- **b** ❌ Hosts that run Bedrock models are AWS infrastructure; AWS patches them as part of security of the cloud.
- **c** ❌ Bedrock is a managed service; AWS operates and updates the operating system and everything beneath it.
- **d** ❌ Physical data center security is always AWS's responsibility.

**The concept.** The shared responsibility model splits security into AWS's part (security of the cloud) and the customer's part (security in the cloud); using a managed AI service does not move the customer's data off the customer's side.

**Why this is correct.** The retailer always owns its data: what goes into prompts, how sensitive it is and how it is protected. Patching model hosts, the service's operating system and physical data center security are all AWS's job for a managed service like Amazon Bedrock. The more managed the service, the more layers AWS runs, but data, access and configuration stay with the customer.

**How to reason it out**

1. Place each task on one side: infrastructure and service operation, or customer data and configuration.
2. Hosts, operating systems and buildings belong to AWS for a managed service.
3. The data the customer puts into prompts belongs to the customer.

> **Exam tip:** Managed AI service: AWS runs the infrastructure; you own your data, access and configuration.

</details>

📖 Learn this topic: [Securing AI Systems on AWS: IAM, Encryption, Guardrails, and Grounding](https://www.savemycert.com/revision/aws-ai-practitioner/securing-ai-systems-aws/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 19

*Security, Compliance, and Governance for AI Solutions*

**Before fine-tuning a model, a team must find out which objects in its Amazon S3 training buckets contain names, payment card numbers, or health identifiers so they can be removed. Which AWS service automates this discovery?** Choose one.

- **a.** Amazon GuardDuty
- **b.** Amazon Macie
- **c.** Amazon Inspector
- **d.** AWS Config

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ GuardDuty detects threats (suspicious activity, malware) from logs and events; it does not classify the personal data inside objects.
- **b** ✅ Correct. Macie uses machine learning and pattern matching to discover sensitive data such as PII in Amazon S3 and reports where it is.
- **c** ❌ Inspector scans workloads such as EC2 instances, container images and Lambda functions for software vulnerabilities, not S3 objects for personal data.
- **d** ❌ Config records and evaluates resource configuration, such as whether a bucket is encrypted, not the contents of the objects.

**The concept.** Amazon Macie discovers and reports sensitive data, such as personally identifiable information, stored in Amazon S3.

**Why this is correct.** The need is to look inside S3 objects and find personal data before it is baked into a model. That is Macie's job. Inspector looks for software vulnerabilities, GuardDuty looks for threats in account activity, and Config looks at resource settings; none of them classifies the data inside objects.

**How to reason it out**

1. Identify the target: the contents of S3 objects.
2. Identify the finding: sensitive personal data.
3. Match 'find PII in S3' to Amazon Macie and rule out the vulnerability, threat and configuration services.

> **Exam tip:** Find PII inside S3 data: Amazon Macie.

</details>

📖 Learn this topic: [Securing AI Systems on AWS: IAM, Encryption, Guardrails, and Grounding](https://www.savemycert.com/revision/aws-ai-practitioner/securing-ai-systems-aws/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

## Question 20

*Security, Compliance, and Governance for AI Solutions*

**A governance team must see the full history of settings on the Amazon S3 buckets that hold model training data, and be notified when any bucket stops meeting the team's encryption rule. Which AWS service should the team use?** Choose one.

- **a.** AWS Trusted Advisor
- **b.** AWS Config
- **c.** AWS CloudTrail
- **d.** Amazon Inspector

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Trusted Advisor runs AWS's own fixed best-practice checks; it does not keep a settings history or evaluate your custom rules.
- **b** ✅ AWS Config records each resource's configuration over time and evaluates it against rules, flagging a bucket as noncompliant when it drifts.
- **c** ❌ CloudTrail records the API calls that were made, not a running history of each bucket's settings evaluated against a rule.
- **d** ❌ Inspector scans compute and container images for software vulnerabilities; it does not track bucket settings against your rules.

**The concept.** AWS Config tracks resource configuration over time and evaluates it against rules.

**Why this is correct.** Keeping a history of resource settings and flagging drift from a rule is what AWS Config does. CloudTrail is tempting because it also records changes, but it records the API calls, not the evaluated state; Trusted Advisor checks AWS-defined best practices rather than your own rules; Inspector looks for vulnerabilities.

**How to reason it out**

1. Identify the need: a settings history plus evaluation against the team's own rule.
2. Separate state (configuration) from actions (API calls) and from vulnerabilities.
3. The service that records configuration and evaluates rules is AWS Config.

> **Exam tip:** Configuration history + compliance rules = AWS Config.

</details>

📖 Learn this topic: [AI Governance and Compliance on AWS: Config, CloudTrail, and Audit Manager](https://www.savemycert.com/revision/aws-ai-practitioner/ai-governance-compliance-aws/?utm_source=github&utm_medium=readme&utm_campaign=aif-c01-study-guide)

---

[← Back to the AIF-C01 study guide](README.md)
