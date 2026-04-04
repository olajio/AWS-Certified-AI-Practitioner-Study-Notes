# AWS Certified AI Practitioner (AIF-C01) Study Guide

> Comprehensive study notes covering all five exam domains, AWS AI/ML services, generative AI, foundation models, responsible AI, and security & governance.

---

## Table of Contents

- [Exam Overview](#exam-overview)
  - [Target Candidate](#target-candidate)
  - [Exam Format](#exam-format)
  - [Domain Weightings](#domain-weightings)
- [Introduction to Cloud Computing and AWS](#introduction-to-cloud-computing-and-aws)
  - [Key Cloud Concepts for AI Practitioners](#key-cloud-concepts-for-ai-practitioners)
  - [AWS Shared Responsibility Model](#aws-shared-responsibility-model)
- [Domain 1: Fundamentals of AI and ML (20%)](#domain-1-fundamentals-of-ai-and-ml-20)
  - [1.1 Basic AI Concepts and Terminology](#11-basic-ai-concepts-and-terminology)
  - [1.2 Practical Use Cases for AI](#12-practical-use-cases-for-ai)
  - [1.3 The ML Development Lifecycle](#13-the-ml-development-lifecycle)
- [Domain 2: Fundamentals of Generative AI (24%)](#domain-2-fundamentals-of-generative-ai-24)
  - [2.1 Generative AI Concepts](#21-generative-ai-concepts)
  - [2.2 Capabilities and Limitations](#22-capabilities-and-limitations-of-generative-ai)
  - [2.3 AWS Infrastructure for Generative AI](#23-aws-infrastructure-for-generative-ai)
- [AWS Managed AI Services](#aws-managed-ai-services)
  - [Amazon Comprehend](#amazon-comprehend)
  - [Amazon Translate](#amazon-translate)
  - [Amazon Transcribe](#amazon-transcribe)
  - [Amazon Polly](#amazon-polly)
  - [Amazon Rekognition](#amazon-rekognition)
  - [Amazon Lex](#amazon-lex)
  - [Amazon Personalize](#amazon-personalize)
  - [Amazon Textract](#amazon-textract)
  - [Amazon Kendra](#amazon-kendra)
  - [Amazon Mechanical Turk](#amazon-mechanical-turk)
  - [Amazon Augmented AI (A2I)](#amazon-augmented-ai-a2i)
  - [AI Hardware on AWS](#ai-hardware-on-aws)
  - [AWS AI Services Quick Reference](#aws-ai-services-quick-reference)
- [Amazon SageMaker](#amazon-sagemaker)
  - [Key SageMaker Components](#key-sagemaker-components)
  - [SageMaker Inference Options](#sagemaker-inference-options)
- [Domain 3: Applications of Foundation Models (28%)](#domain-3-applications-of-foundation-models-28)
  - [3.1 Design Considerations](#31-design-considerations-for-fm-applications)
  - [3.2 Prompt Engineering](#32-prompt-engineering)
  - [3.3 Training and Fine-tuning](#33-training-and-fine-tuning-foundation-models)
  - [3.4 Evaluating Foundation Models](#34-evaluating-foundation-model-performance)
- [Domain 4: Guidelines for Responsible AI (14%)](#domain-4-guidelines-for-responsible-ai-14)
  - [4.1 Developing Responsible AI Systems](#41-developing-responsible-ai-systems)
  - [4.2 Transparent and Explainable AI](#42-transparent-and-explainable-ai)
- [Domain 5: Security, Compliance, and Governance (14%)](#domain-5-security-compliance-and-governance-14)
  - [5.1 Securing AI Systems](#51-securing-ai-systems)
  - [5.2 Governance and Compliance](#52-governance-and-compliance)
- [AWS Security Services Reference](#aws-security-services-reference)
- [Glossary](#glossary)
- [Official AWS Resources](#official-aws-resources)

---

## Exam Overview

The AWS Certified AI Practitioner (AIF-C01) certification validates foundational knowledge of artificial intelligence, machine learning, and generative AI concepts along with associated AWS services and tools. It is designed for individuals regardless of specific job role who want to demonstrate understanding of how AI/ML technologies can be applied on AWS.

### Target Candidate

The ideal candidate has up to six months of exposure to AI/ML technologies on AWS. You are expected to use but not necessarily build AI/ML solutions. Familiarity is recommended with core AWS services such as Amazon EC2, Amazon S3, AWS Lambda, Amazon Bedrock, and Amazon SageMaker, along with the AWS shared responsibility model, IAM, the global infrastructure (Regions, Availability Zones, edge locations), and service pricing models.

### Exam Format

The exam consists of 65 total questions (50 scored and 15 unscored pilot questions). The unscored questions are not identified during the exam. Scores range from 100 to 1,000, and the minimum passing score is **700**. The exam uses a compensatory scoring model, meaning you do not need to pass each individual domain — only the overall exam.

**Question types include:**

- **Multiple choice** — one correct answer from four options
- **Multiple response** — two or more correct answers from five or more options
- **Ordering** — arrange 3–5 items in the correct sequence
- **Matching** — match items to 3–7 prompts
- **Case study** — one scenario with multiple questions

### Domain Weightings

| Domain | Weight |
|--------|--------|
| Domain 1: Fundamentals of AI and ML | 20% |
| Domain 2: Fundamentals of Generative AI | 24% |
| Domain 3: Applications of Foundation Models | **28%** |
| Domain 4: Guidelines for Responsible AI | 14% |
| Domain 5: Security, Compliance, and Governance | 14% |

> **Exam Tip:** Domains 2 and 3 together account for 52% of the scored content. Prioritize generative AI and foundation model topics accordingly.

---

## Introduction to Cloud Computing and AWS

Cloud computing is the on-demand delivery of IT resources over the internet with pay-as-you-go pricing. Instead of buying, owning, and maintaining physical data centers and servers, you can access technology services such as computing power, storage, and databases on an as-needed basis from a cloud provider like AWS.

### Key Cloud Concepts for AI Practitioners

- **Elasticity and Scalability:** Cloud resources can scale up or down automatically based on demand. This is critical for ML workloads that require burst compute capacity during model training.
- **Pay-as-you-go Pricing:** You pay only for the resources you consume. For AI/ML, this means you can run expensive GPU instances only during training and shut them down afterward.
- **Global Infrastructure:** AWS operates across multiple Regions and Availability Zones worldwide, allowing you to deploy AI applications close to your users and comply with data residency requirements.
- **Managed Services:** AWS offers fully managed AI/ML services that abstract away infrastructure management, letting you focus on building applications rather than managing servers.

### AWS Shared Responsibility Model

AWS is responsible for the security **OF** the cloud (physical infrastructure, networking, hypervisor), while you are responsible for security **IN** the cloud (data, identity management, application-level controls, encryption). When using managed AI services like Amazon Bedrock or Comprehend, AWS handles more of the infrastructure burden, but you remain responsible for your data, access policies, and how you use model outputs.

---

## Domain 1: Fundamentals of AI and ML (20%)

### 1.1 Basic AI Concepts and Terminology

#### AI, ML, and Deep Learning Hierarchy

- **Artificial Intelligence (AI):** The broadest concept — any technique that enables machines to mimic human intelligence. This includes rule-based systems, expert systems, and machine learning.
- **Machine Learning (ML):** A subset of AI where systems learn patterns from data without being explicitly programmed. ML algorithms improve their performance as they are exposed to more data over time.
- **Deep Learning (DL):** A subset of ML that uses neural networks with multiple layers (hence "deep") to learn complex patterns. Deep learning powers most modern AI breakthroughs including image recognition, NLP, and generative AI.

#### Key Terminology

| Term | Definition |
|------|-----------|
| **Algorithm** | A set of step-by-step instructions or rules that a model follows to learn from data (e.g., linear regression, decision trees, gradient boosting) |
| **Model** | The output of training an algorithm on data. Captures learned patterns for making predictions on new data |
| **Training** | Feeding labeled or unlabeled data to an algorithm so it can learn patterns by adjusting internal parameters |
| **Inferencing** | Using a trained model to make predictions. Can be real-time (single predictions) or batch (processing large datasets) |
| **Neural Network** | Computing system inspired by the human brain, with layers of interconnected nodes whose connection weights adjust during training |
| **LLM** | Large Language Model — a deep learning model trained on massive text datasets to understand and generate human language (e.g., GPT, Claude, Titan) |
| **Computer Vision** | AI field enabling machines to interpret visual data such as images and video |
| **NLP** | Natural Language Processing — enabling machines to understand, interpret, and generate human language |
| **Bias** | Systematic errors in model predictions from imbalanced data or flawed assumptions, potentially causing unfair outcomes |
| **Fairness** | The principle that AI systems should produce equitable results across demographic groups |
| **Overfitting** | Model learns training data too well (including noise), resulting in poor performance on new data |
| **Underfitting** | Model too simple to capture underlying patterns, performing poorly on both training and test data |

#### Types of Data in AI Models

| Data Type | Description | Example |
|-----------|-------------|---------|
| Labeled | Data with known output/target values | Email tagged as spam or not spam |
| Unlabeled | Data without predefined output values | Raw customer transaction logs |
| Structured | Organized in rows and columns (tabular) | SQL database, CSV spreadsheet |
| Unstructured | No predefined schema | Images, audio, free-form text, video |
| Time-series | Data points indexed in time order | Stock prices, IoT sensor readings |
| Tabular | Rows = records, columns = features | Customer demographics table |
| Image | Pixel-based visual data | X-rays, satellite imagery |
| Text | Natural language content | Reviews, documents, chat logs |

#### Types of Machine Learning

**Supervised Learning**

The algorithm learns from labeled data (input-output pairs). The goal is to learn a mapping function so it can predict outputs for new inputs.

- **Classification:** Predicting a discrete label — spam detection, image classification, sentiment analysis
- **Regression:** Predicting a continuous number — house prices, demand forecasting, temperature prediction

**Unsupervised Learning**

The algorithm works with unlabeled data to discover hidden patterns. No target variable is provided.

- **Clustering:** Grouping similar data points — customer segmentation, anomaly detection, document grouping
- **Dimensionality Reduction:** Reducing features while preserving important information — PCA, t-SNE
- **Association:** Finding relationship rules — market basket analysis ("customers who buy X also buy Y")

**Reinforcement Learning**

An agent learns by interacting with an environment, receiving rewards or penalties. The goal is to learn a policy that maximizes cumulative reward. Used in robotics, game playing, autonomous vehicles, and recommendations. AWS DeepRacer teaches RL concepts.

### 1.2 Practical Use Cases for AI

AI/ML adds value when problems involve pattern recognition at scale, automation of repetitive decisions, or personalized experiences. It is **not** appropriate when a deterministic rule-based answer is required, the cost of errors is unacceptable without human oversight, or there is insufficient data.

| Use Case | ML Technique | AWS Service |
|----------|-------------|-------------|
| Fraud detection | Classification / Anomaly detection | SageMaker, Fraud Detector |
| Product recommendations | Collaborative / Content-based filtering | Amazon Personalize |
| Sentiment analysis | NLP Classification | Amazon Comprehend |
| Image/video analysis | Computer Vision (CNNs) | Amazon Rekognition |
| Speech-to-text | Automatic Speech Recognition | Amazon Transcribe |
| Text-to-speech | Neural TTS | Amazon Polly |
| Document processing | OCR + NLP | Amazon Textract |
| Language translation | Neural Machine Translation | Amazon Translate |
| Demand forecasting | Time-series Regression | Amazon Forecast |
| Chatbots / Virtual agents | NLU + Dialog Management | Amazon Lex |
| Enterprise search | Semantic Search / NLP | Amazon Kendra |

### 1.3 The ML Development Lifecycle

#### ML Pipeline Stages

1. **Business Problem Definition:** Clearly define the problem and success metrics. Determine whether ML is the right approach.
2. **Data Collection:** Gather relevant data from databases, APIs, logs, or third-party sources. Data quality directly impacts model quality.
3. **Exploratory Data Analysis (EDA):** Analyze data to understand distributions, correlations, missing values, and outliers.
4. **Data Pre-processing:** Clean and transform raw data — handle missing values, normalize/scale features, encode categorical variables, split into train/validation/test sets.
5. **Feature Engineering:** Create new features or transform existing ones to improve model performance using domain knowledge.
6. **Model Training:** Select an algorithm, feed training data, let it learn patterns by minimizing the loss function.
7. **Hyperparameter Tuning:** Optimize learning rate, number of layers, regularization using grid search, random search, or Bayesian optimization.
8. **Model Evaluation:** Assess performance using appropriate metrics for the task.
9. **Model Deployment:** Deploy as an API endpoint (real-time) or batch job for production use.
10. **Monitoring and Re-training:** Continuously monitor for data drift and concept drift. Re-train periodically with fresh data.

#### Model Performance Metrics

| Metric | Type | What It Measures |
|--------|------|-----------------|
| Accuracy | Classification | Percentage of correct predictions overall |
| Precision | Classification | Of positive predictions, how many were actually positive |
| Recall (Sensitivity) | Classification | Of actual positives, how many were correctly identified |
| F1 Score | Classification | Harmonic mean of precision and recall |
| AUC-ROC | Classification | Model's ability to distinguish between classes across thresholds |
| RMSE | Regression | Root mean squared error; penalizes large errors more |
| MAE | Regression | Mean absolute error; average magnitude of errors |

#### MLOps Fundamentals

MLOps (Machine Learning Operations) applies DevOps principles to ML workflows. Key concepts include: repeatable and automated pipelines, experiment tracking, model versioning, CI/CD for ML, scalable training infrastructure, model monitoring in production, and managing technical debt from data dependencies.

**AWS services supporting MLOps:**

- **SageMaker Pipelines** — workflow orchestration
- **SageMaker Model Registry** — version management
- **SageMaker Model Monitor** — production monitoring
- **SageMaker Experiments** — experiment tracking

---

## Domain 2: Fundamentals of Generative AI (24%)

### 2.1 Generative AI Concepts

Generative AI refers to AI systems that can create new content — text, images, audio, video, or code — based on patterns learned from training data. Unlike traditional ML that classifies or predicts, generative models produce novel outputs.

#### Core Terminology

| Term | Definition |
|------|-----------|
| **Foundation Model (FM)** | A large AI model pre-trained on broad datasets adaptable for many tasks. Examples: Claude (Anthropic), Titan (Amazon), Llama (Meta), Mistral |
| **Tokens** | Basic units of text that LLMs process. Can be a word, sub-word, or character. Pricing is typically per-token |
| **Embeddings** | Numerical vector representations capturing semantic meaning. Similar items have close vectors |
| **Vectors** | Arrays of numbers representing data in multi-dimensional space. Similarity measured by cosine similarity |
| **Chunking** | Breaking large documents into smaller pieces before embedding. Strategies: fixed-size, semantic, hierarchical |
| **Transformer** | Neural network architecture behind most LLMs. Uses self-attention to weigh importance of input parts |
| **Diffusion Model** | Generative model for images. Learns to reverse a noise-adding process. Used by Amazon Titan Image Generator |
| **Multi-modal Model** | Model that processes and generates multiple data types (text, images, audio, video) |
| **Prompt Engineering** | Designing inputs to guide model outputs. Covered in detail in [Domain 3](#32-prompt-engineering) |

#### Generative AI Use Cases

- **Text generation:** content creation, summarization, translation, email drafting
- **Code generation:** code completion, debugging, documentation, code review
- **Image generation:** product mockups, marketing visuals, design prototyping
- **Chatbots and virtual agents:** customer service, internal helpdesks, FAQ automation
- **Search and recommendation:** semantic search, personalized content discovery
- **Audio and video generation:** voice synthesis, video summarization, narration

#### Foundation Model Lifecycle

1. **Data Selection:** Choose large, diverse, high-quality datasets. Data quality directly affects model capabilities.
2. **Model Selection:** Choose architecture (transformer, diffusion) and size based on use case and cost.
3. **Pre-training:** Train on massive datasets using self-supervised learning. Most compute-intensive phase.
4. **Fine-tuning:** Adapt for specific tasks/domains using smaller, task-specific datasets.
5. **Evaluation:** Assess with automated benchmarks and human evaluation.
6. **Deployment:** Make available via API endpoints.
7. **Feedback and Iteration:** Collect feedback, monitor performance, iterate.

### 2.2 Capabilities and Limitations of Generative AI

#### Advantages

- **Adaptability:** A single foundation model handles many tasks through prompting and fine-tuning
- **Speed to market:** Pre-trained models dramatically reduce development time
- **Simplicity:** Natural language interfaces make AI accessible to non-technical users
- **Efficiency:** Automates content creation and processing tasks requiring significant human effort

#### Limitations and Challenges

- **Hallucinations:** Models generate plausible-sounding but factually incorrect information
- **Nondeterminism:** Same prompt can produce different outputs across runs
- **Interpretability:** Difficult to understand why a model generated a specific response
- **Inaccuracy:** Models may produce outdated information (limited to training data cutoff)
- **Cost:** Large models are expensive at scale; token-based pricing grows with volume
- **Data privacy:** Sensitive data in prompts could be retained or exposed

### 2.3 AWS Infrastructure for Generative AI

#### Amazon Bedrock

Amazon Bedrock is a fully managed service providing access to high-performing foundation models from leading AI companies (Anthropic, Meta, Mistral, Cohere, Stability AI, Amazon) through a unified API. It is the central AWS service for building generative AI applications.

**Key Features:**

- **Model Choice:** Access multiple FMs through a single API. Switch models by changing a parameter.
- **Knowledge Bases:** Implement RAG by connecting data sources (S3, Confluence, SharePoint, web) to FMs. Handles chunking, embedding, vector storage, and retrieval automatically.
- **Agents:** Build autonomous agents that break down tasks, create execution plans, call APIs, and query knowledge bases.
- **Guardrails:** Configure content filters, denied topics, PII redaction, and safety controls for inputs and outputs.
- **Model Customization:** Fine-tune FMs or continue pre-training with your data.
- **Model Evaluation:** Compare outputs across models using built-in or custom evaluation datasets.
- **Prompt Management:** Create, version, and manage prompt templates.

#### Amazon Q

Amazon Q is a generative AI assistant for business and development:

- **Amazon Q Business:** AI assistant connected to enterprise data sources for answering questions and generating content
- **Amazon Q Developer:** AI coding companion providing code suggestions, explanations, and debugging within IDEs
- **Amazon Q in other services:** Available in QuickSight (BI) and Connect (contact center)

#### Amazon SageMaker JumpStart

A hub of pre-trained models (including FMs) you can deploy with a few clicks. Useful for deploying open-source or third-party FMs on your own dedicated infrastructure rather than Bedrock's serverless approach.

#### PartyRock (Amazon Bedrock Playground)

A no-code environment for experimenting with generative AI. Build and share AI apps without code or an AWS account. Useful for prototyping and learning.

#### Cost Considerations

- **Token-based pricing:** On-demand charges per input/output token. Larger models cost more per token.
- **Provisioned Throughput:** Reserve capacity for consistent performance at predictable costs.
- **Batch inference:** Process large datasets asynchronously at up to 50% lower cost.
- **Model selection trade-offs:** Smaller models are cheaper and faster but may sacrifice quality. Intelligent prompt routing can automatically choose models based on complexity.

---

## AWS Managed AI Services

AWS offers pre-trained, managed AI services accessible via API calls without ML expertise.

### Amazon Comprehend

NLP service that extracts insights from text: sentiment analysis (positive/negative/neutral/mixed), entity detection (people, places, dates, organizations), key phrase extraction, language identification, and topic modeling. **Comprehend Medical** handles clinical text with medical ontologies (ICD-10-CM, RxNorm, SNOMED CT). **Custom Comprehend** trains custom entity recognition and classification models.

### Amazon Translate

Neural machine translation for 75+ languages. Supports real-time and batch translation. Custom terminology files ensure correct translation of brand names and domain terms. Integrates with S3 and Lambda.

### Amazon Transcribe

Automatic speech recognition (ASR) converting speech to text. Supports real-time streaming and batch processing. Features: custom vocabularies, automatic language ID, speaker diarization, PII redaction, custom language models. **Transcribe Medical** (HIPAA-eligible) for healthcare. **Transcribe Call Analytics** for contact centers with summarization and sentiment detection.

### Amazon Polly

Text-to-speech using neural TTS technology. Multiple languages, voices, and speaking styles. Customize with lexicons and SSML (Speech Synthesis Markup Language) for pitch, rate, volume, emphasis. Use cases: accessibility, IVR, e-learning, content creation.

### Amazon Rekognition

Deep learning-powered image and video analysis. Detects objects, scenes, activities; identifies and compares faces; recognizes celebrities; detects text in images; content moderation; video tracking. **Custom Labels** trains custom image classification with your labeled images.

### Amazon Lex

Build chatbots and voice assistants using Alexa technology. Provides NLU (intent recognition) and ASR (speech-to-text). Integrates with Lambda (fulfillment), Connect (contact center), and Kendra (enterprise search).

### Amazon Personalize

Fully managed real-time recommendation service using Amazon.com's technology. Provide interaction data, item metadata, and user metadata — Personalize automatically trains and deploys models. Supports recommended-for-you, frequently-bought-together, and personalized ranking.

### Amazon Textract

ML-powered extraction of text, handwriting, tables, forms, and structured data from documents/PDFs/images. Understands document layout and relationships (key-value pairs, table structures). Integrates with A2I for human review. Use cases: invoice processing, mortgage applications, medical records.

### Amazon Kendra

Intelligent enterprise search powered by ML. Provides accurate answers to natural language queries across S3, SharePoint, Salesforce, databases, and file systems. Understands context and intent beyond keyword search. Learns from user interactions. Frequently used in RAG architectures with Bedrock.

### Amazon Mechanical Turk

Crowdsourcing marketplace for Human Intelligence Tasks (HITs). In AI/ML context: data labeling, model evaluation, content moderation, creating training datasets. Essential for building labeled datasets for supervised learning.

### Amazon Augmented AI (A2I)

Human review workflows for ML predictions. Use when human oversight is needed for low-confidence predictions or sensitive decisions. Built-in integrations with Textract and Rekognition. Supports custom ML models. Define conditions for human review, configure workforce, and A2I orchestrates the process.

### AI Hardware on AWS

- **AWS Trainium:** Custom ML chips for training. Trn1 instances for high-performance, cost-effective training.
- **AWS Inferentia:** Custom chips for inference. Inf1/Inf2 instances for low-latency, high-throughput deployed models.
- **NVIDIA GPU instances:** P4, P5, G5, G6 for general ML training and inference.
- **AWS Graviton:** ARM-based processors for cost-effective non-GPU inference workloads.

### AWS AI Services Quick Reference

| Service | Category | Primary Function |
|---------|----------|-----------------|
| Amazon Bedrock | Generative AI | FM access, RAG, agents, guardrails |
| Amazon SageMaker | ML Platform | Build, train, deploy custom ML models |
| Amazon Comprehend | NLP | Sentiment, entities, key phrases, PII |
| Amazon Translate | Language | Neural machine translation (75+ languages) |
| Amazon Transcribe | Speech | Speech-to-text (streaming and batch) |
| Amazon Polly | Speech | Text-to-speech (neural voices) |
| Amazon Rekognition | Vision | Image/video analysis, face detection, moderation |
| Amazon Lex | Conversational AI | Chatbots and voice assistants |
| Amazon Personalize | Recommendations | Real-time personalized recommendations |
| Amazon Textract | Document AI | Extract text, tables, forms from documents |
| Amazon Kendra | Search | Intelligent enterprise search |
| Amazon A2I | Human-in-the-loop | Human review workflows |
| Amazon Q | AI Assistant | Enterprise and developer AI assistant |
| Amazon Forecast | Time-series | Time-series forecasting |
| Amazon Fraud Detector | Security | Real-time fraud detection |

---

## Amazon SageMaker

Amazon SageMaker is AWS's comprehensive ML platform for building, training, and deploying machine learning models at scale.

### Key SageMaker Components

| Component | Description |
|-----------|-------------|
| **SageMaker Studio** | Web-based IDE for all ML development tasks |
| **SageMaker Notebooks** | Managed Jupyter notebooks for interactive development |
| **SageMaker Data Wrangler** | Visual data preparation with 300+ built-in transforms |
| **SageMaker Feature Store** | Centralized feature repository (online + offline access) |
| **SageMaker Training** | Managed infrastructure for distributed training, spot instances, auto-tuning |
| **SageMaker Pipelines** | CI/CD for ML — build, automate, manage workflows as DAGs |
| **SageMaker Model Registry** | Track model versions, metadata, approval status, deployment history |
| **SageMaker Model Monitor** | Monitor for data drift, quality degradation, bias drift |
| **SageMaker Clarify** | Detect bias in data/models; SHAP-based feature importance explanations |
| **SageMaker Model Cards** | Documentation templates for model details, ethics, and governance |
| **SageMaker JumpStart** | Hub of pre-trained models, solution templates, example notebooks |
| **SageMaker Canvas** | No-code ML for business analysts via point-and-click interface |

### SageMaker Inference Options

| Type | Use Case | Characteristics |
|------|----------|----------------|
| Real-time | Interactive applications | Persistent endpoint, low latency, always-on |
| Serverless | Intermittent traffic | Auto-scales to zero, cold start latency |
| Batch Transform | Large dataset processing | Process entire datasets, cost-effective |
| Asynchronous | Large payload, long processing | Queue-based, up to 1GB payloads, timeout up to 1hr |

---

## Domain 3: Applications of Foundation Models (28%)

> This is the highest-weighted domain on the exam.

### 3.1 Design Considerations for FM Applications

#### Model Selection Criteria

- **Cost:** Token pricing varies significantly. Smaller models are cheaper but may need more tokens for same quality.
- **Modality:** Text-only vs. text-and-image vs. multi-modal capabilities.
- **Latency:** Smaller models generally offer lower latency for real-time apps.
- **Context window:** Different max input/output lengths. Match to your document sizes.
- **Language support:** Ensure strong performance in required languages.
- **Customization options:** Fine-tuning vs. prompt-only customization.
- **Compliance and licensing:** Model licensing terms and regulatory requirements.

#### Inference Parameters

| Parameter | Description |
|-----------|-------------|
| **Temperature** | Controls randomness. Low (0.0–0.3) = focused/deterministic. High (0.7–1.0) = creative/varied. Use low for factual tasks, high for creative. |
| **Top-p** | Cumulative probability threshold for token selection. Lower = more probable tokens only. |
| **Top-k** | Limits selection to the top k most probable next tokens. |
| **Max Tokens** | Maximum response length. Controls cost and length. |
| **Stop Sequences** | Strings that tell the model to stop generating. Controls output format. |

#### Retrieval Augmented Generation (RAG)

RAG enhances FM responses by retrieving relevant information from external data sources before generating answers. Instead of relying solely on training data, RAG fetches up-to-date, domain-specific information.

**How RAG works:**

1. User submits a query
2. Query is converted into an embedding (vector)
3. Embedding searches a vector database for similar documents
4. Retrieved documents are added to the prompt as context
5. FM generates a response using query + retrieved context

**AWS services for RAG:**

- **Amazon Bedrock Knowledge Bases:** Fully managed RAG. Handles ingestion, chunking, embedding, storage, retrieval. Data sources: S3, Confluence, SharePoint, web crawlers.
- **Vector store options:** OpenSearch Serverless, Aurora (pgvector), Neptune Analytics (GraphRAG), DocumentDB, RDS for PostgreSQL, Pinecone, Redis Enterprise Cloud.

#### Customization Cost Trade-offs

| Approach | Cost | Effort | Best For |
|----------|------|--------|----------|
| Prompt Engineering | Lowest | Low | Quick customization, no training |
| In-context Learning (Few-shot) | Low | Low | Providing examples in the prompt |
| RAG | Medium | Medium | Adding external/current knowledge |
| Fine-tuning | High | High | Domain-specific behavior and style |
| Continued Pre-training | Highest | Highest | Teaching entirely new domain knowledge |

#### Agents for Amazon Bedrock

Agents extend FMs with reasoning, planning, and action capabilities. An agent breaks down complex requests into steps, determines which tools/APIs to call, executes actions, and synthesizes results. Agents connect to knowledge bases, call external APIs via action groups (Lambda), and maintain conversation context.

### 3.2 Prompt Engineering

The practice of designing inputs to guide foundation models toward desired outputs.

#### Prompt Components

- **Instruction:** Clear directive (e.g., "Summarize this in three bullet points")
- **Context:** Background information for understanding the task
- **Input Data:** Content to process or respond to
- **Output Format:** How the response should be structured (JSON, bullets, length)
- **Negative Prompts:** What the model should NOT do or include

#### Prompting Techniques

| Technique | Description | When to Use |
|-----------|-------------|-------------|
| Zero-shot | No examples; rely on model's training | Simple, well-understood tasks |
| Single-shot (One-shot) | One example of desired input/output | Light format guidance needed |
| Few-shot | 2–5 examples of desired input/output | Specific formatting or style required |
| Chain-of-thought | Ask model to explain reasoning step-by-step | Complex reasoning, math, logic |
| Prompt Templates | Reusable structured prompts with placeholders | Consistent, repeatable interactions |

**Best Practices:**

- Be specific and clear; avoid ambiguity
- Provide context and examples for complex tasks
- Specify desired output format explicitly
- Use delimiters (XML tags, triple quotes) to separate instructions from content
- Iterate and experiment — small wording changes significantly affect results
- Use system prompts for persistent behavior/constraints
- Test with diverse inputs for robustness

#### Prompt Engineering Risks

| Risk | Description | Mitigation |
|------|-------------|------------|
| **Prompt Injection** | Malicious inputs override model instructions | Input validation, guardrails, output filtering |
| **Prompt Leaking** | Tricks model into revealing system prompt | Defensive prompt design, guardrails |
| **Jailbreaking** | Bypasses safety filters and restrictions | Bedrock Guardrails, layered safety controls |
| **Prompt Poisoning** | Manipulated training/fine-tuning data | Data quality controls, monitoring |

### 3.3 Training and Fine-tuning Foundation Models

| Method | Description |
|--------|-------------|
| **Pre-training** | Training from scratch on massive datasets. Extremely expensive. Most organizations use existing pre-trained FMs. |
| **Fine-tuning** | Adapting a pre-trained model with smaller, task-specific data. Methods: instruction tuning, domain adaptation. |
| **Continued Pre-training** | Extending pre-training on domain-specific data for deep domain knowledge (legal, medical, financial). More expensive than fine-tuning. |
| **Transfer Learning** | Leveraging knowledge from one task to improve another. FMs inherently use this. |
| **RLHF** | Training using human preference feedback to learn helpfulness and safety. |

**Data preparation for fine-tuning:**

- Curate high-quality, representative data aligned with target use case
- Ensure diversity to avoid amplifying bias
- Apply governance: track lineage, ensure licensing, protect sensitive data
- Label accurately and consistently (consider SageMaker Ground Truth)
- Format as required (typically JSONL with prompt/completion pairs)

### 3.4 Evaluating Foundation Model Performance

#### Automated Metrics

| Metric | Purpose |
|--------|---------|
| **ROUGE** | Measures overlap between generated and reference text. For summarization. Variants: ROUGE-1, ROUGE-2, ROUGE-L |
| **BLEU** | Measures n-gram precision overlap. For translation evaluation |
| **BERTScore** | Semantic similarity using contextual embeddings. Captures meaning beyond word overlap |
| **Perplexity** | How well a model predicts text. Lower = better predictive ability |

#### Human Evaluation

Automated metrics have limitations. Human evaluation assesses helpfulness, accuracy, coherence, safety, and relevance that automated metrics cannot fully capture. Essential for conversational quality and subtle errors. Amazon Bedrock provides model evaluation with both automatic and human evaluation workflows.

#### Business Metrics

Foundation model success should ultimately be measured by: user engagement, task completion rate, productivity gains, customer satisfaction, cost per interaction, conversion rates, and ROI.

---

## Domain 4: Guidelines for Responsible AI (14%)

### 4.1 Developing Responsible AI Systems

Responsible AI ensures systems are fair, transparent, safe, and beneficial throughout the ML lifecycle.

#### Pillars of Responsible AI

| Pillar | Description |
|--------|-------------|
| **Fairness** | Equitable treatment regardless of race, gender, age, etc. Requires diverse data and bias auditing |
| **Inclusivity** | Works well for people of all backgrounds, abilities, languages |
| **Robustness** | Reliable performance across conditions; handles edge cases gracefully |
| **Safety** | Prevents harm; includes human oversight for high-stakes decisions |
| **Veracity** | Provides accurate information; indicates uncertainty; minimizes hallucinations |
| **Transparency** | Clearly communicates capabilities, limitations, and intended use |
| **Privacy** | Protects personal data; complies with data protection regulations |

#### Bias in AI

Bias enters at multiple stages: data collection (sampling, historical bias), feature engineering (proxy variables), model training (amplification), deployment (feedback loops).

**Effects:** Unfair outcomes, inaccurate predictions, loss of trust, legal liability, regulatory violations.

**Tools for detection and mitigation:**

- **SageMaker Clarify:** Pre-training and post-training bias detection across multiple metrics
- **SageMaker Model Monitor:** Continuous monitoring for bias drift and data drift
- **Amazon A2I:** Human review for high-risk predictions
- **Human audits:** Regular manual review by diverse teams
- **Subgroup analysis:** Evaluate performance across demographic groups

#### Legal and Ethical Risks of Generative AI

- **Intellectual property:** Generated content may reproduce copyrighted material
- **Hallucinations in high-stakes contexts:** Incorrect outputs in medical/legal/financial use
- **Loss of customer trust:** Biased or harmful outputs damage reputation
- **End user risk:** Over-reliance on AI without verification
- **Environmental considerations:** Large model training consumes significant energy

### 4.2 Transparent and Explainable AI

Transparency = communicating what a system does, how it works, its limitations. Explainability = understanding and communicating why a model made a specific decision.

**Key tools and practices:**

- **SageMaker Model Cards:** Structured documentation for model purpose, data, metrics, limitations, ethics
- **SageMaker Clarify feature importance:** SHAP values explain which features most influenced predictions
- **Guardrails for Bedrock:** Configurable safety controls for content filtering, topic restrictions, PII handling
- **Open-source models:** Full inspection of architecture, weights, and training data when transparency is paramount

> **Trade-off:** Simple models (linear regression, decision trees) are more explainable but less powerful. Complex deep learning models are more capable but harder to interpret.

---

## Domain 5: Security, Compliance, and Governance (14%)

### 5.1 Securing AI Systems

#### AWS Security Services for AI

| Service | Function |
|---------|----------|
| **IAM** | Roles, policies, permissions; least-privilege access to AI resources |
| **Encryption (KMS)** | Data encrypted at rest and in transit. Bedrock, SageMaker support by default |
| **Amazon Macie** | ML-powered sensitive data (PII) discovery in S3 |
| **AWS PrivateLink** | Private endpoints within VPC; traffic stays off public internet |
| **AWS CloudTrail** | Records all API calls for auditing and compliance |

#### Security Considerations for AI

- **Prompt injection:** Malicious inputs manipulate model behavior → input validation, Bedrock Guardrails
- **Data poisoning:** Corrupted training data → quality controls, provenance tracking
- **Model theft:** Unauthorized access to weights → access controls, encryption, isolation
- **Data leakage:** Sensitive info exposed in outputs → data sanitization, PII redaction
- **Infrastructure protection:** Secure compute/storage/network → VPCs, security groups, private endpoints

#### Data Governance for AI

| Practice | Description |
|----------|-------------|
| **Data lineage** | Track origin, transformations, and usage throughout ML pipeline |
| **Data cataloging** | Use AWS Glue Data Catalog for metadata, schema, quality, access controls |
| **Source citation** | Document data sources for training and RAG. Use SageMaker Model Cards |
| **Data quality** | Implement validation, profiling, cleansing in ML pipeline |
| **Access control** | Fine-grained controls for training data, model artifacts, endpoints |
| **Data integrity** | Protect from modification using checksums, versioning, access logging |

### 5.2 Governance and Compliance

#### Regulatory Standards

- **ISO standards:** ISO 27001 (info security), ISO/IEC 42001 (AI management). AWS maintains certifications.
- **SOC reports:** SOC 1, 2, 3 provide independent assurance. Available via AWS Artifact.
- **Algorithm accountability laws:** EU AI Act, state-level laws requiring transparency, impact assessments, human oversight for high-risk AI.

#### AWS Governance Services

| Service | Purpose |
|---------|---------|
| **AWS Config** | Tracks resource configurations and compliance over time |
| **Amazon Inspector** | Automated vulnerability assessment |
| **AWS Audit Manager** | Automates evidence collection for audits |
| **AWS Artifact** | Access AWS compliance reports (SOC, ISO, etc.) |
| **AWS CloudTrail** | Logs all API activity for auditing |
| **AWS Trusted Advisor** | Recommendations for security, performance, cost |

#### Data Governance Strategies

- **Data lifecycle management:** Policies for creation, storage, usage, archival, deletion
- **Logging and monitoring:** Log all AI interactions; use CloudWatch and CloudTrail
- **Data residency:** Keep data in required Regions for sovereignty compliance
- **Retention policies:** Define retention for model artifacts, training data, inference logs
- **Governance frameworks:** Regular review cadence, policy documentation, transparency standards, team training. Consider the **Generative AI Security Scoping Matrix** for classifying GenAI use cases.

---

## AWS Security Services Reference

| Service | Category | Key Function |
|---------|----------|-------------|
| AWS IAM | Identity | Users, roles, policies; least-privilege access |
| AWS KMS | Encryption | Create/manage encryption keys |
| AWS CloudTrail | Auditing | Logs all API calls |
| Amazon CloudWatch | Monitoring | Metrics, logs, alarms |
| Amazon Macie | Data Protection | ML-powered PII discovery in S3 |
| AWS Config | Compliance | Track configurations, evaluate rules |
| Amazon GuardDuty | Threat Detection | ML-based threat detection from logs |
| AWS Security Hub | Security Posture | Centralized security findings |
| AWS Artifact | Compliance Reports | On-demand compliance documentation |
| AWS Audit Manager | Audit | Automated evidence collection |
| Amazon Inspector | Vulnerability | Automated security assessment |
| AWS PrivateLink | Networking | Private connectivity without internet |
| AWS WAF | Application Security | Web application firewall |
| AWS Shield | DDoS Protection | Managed DDoS protection |

---

## Glossary

| Term | Definition |
|------|-----------|
| AI | Technology enabling machines to simulate human intelligence |
| ML | Subset of AI; systems learn from data without explicit programming |
| Deep Learning | ML using multi-layered neural networks |
| LLM | Deep learning model for language understanding and generation |
| Foundation Model | Large pre-trained model adaptable via prompting or fine-tuning |
| Transformer | Architecture using self-attention; basis of modern LLMs |
| Token | Basic text unit processed by language models |
| Embedding | Vector representation capturing semantic meaning |
| RAG | Retrieval Augmented Generation — combining retrieval with generation |
| Fine-tuning | Adapting a pre-trained model with task-specific data |
| RLHF | Reinforcement Learning from Human Feedback |
| Prompt Engineering | Designing inputs to guide model outputs |
| Hallucination | Model generates plausible but incorrect information |
| Inference | Using a trained model to make predictions |
| Bias | Systematic prediction errors causing unfair outcomes |
| Overfitting | Model memorizes training data, fails on new data |
| Underfitting | Model too simple to capture data patterns |
| MLOps | DevOps practices for ML workflows |
| Data Drift | Input data distribution changes over time |
| Concept Drift | Relationship between inputs and outputs changes |
| ROUGE | Metric for evaluating summarization quality |
| BLEU | Metric for evaluating translation quality |
| BERTScore | Semantic similarity metric using embeddings |
| SHAP | Method for explaining predictions via game theory |
| Guardrails | Safety controls for filtering model I/O |
| Vector Database | Database for storing and querying embedding vectors |
| Chunking | Breaking documents into pieces for embedding |
| Temperature | Parameter controlling generation randomness |
| Top-p | Cumulative probability threshold for token selection |

---

## Official AWS Resources

- [AWS Certified AI Practitioner Official Page](https://aws.amazon.com/certification/certified-ai-practitioner/)
- [AWS Certified AI Practitioner Exam Guide (PDF)](https://d1.awsstatic.com/training-and-certification/docs-ai-practitioner/AWS-Certified-AI-Practitioner_Exam-Guide.pdf)
- [Amazon Bedrock Documentation](https://docs.aws.amazon.com/bedrock/)
- [Amazon SageMaker Documentation](https://docs.aws.amazon.com/sagemaker/)

---

*Prepared for Ola — April 2026*
