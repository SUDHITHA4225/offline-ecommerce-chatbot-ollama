# Offline E-Commerce Support Chatbot using Ollama & Llama 3.2

## Project Overview

This project demonstrates the development of an **offline customer support chatbot** for an e-commerce platform using **Ollama** and the **Llama 3.2 (3B)** model.

The system processes user queries locally without relying on external APIs, ensuring **data privacy**, **security**, and **zero operational cost**.

Additionally, the project explores and compares **Zero-Shot** and **One-Shot prompting techniques** to evaluate response quality.

---

## Project Goals

* Build a fully offline AI chatbot for customer support
* Utilize Llama 3.2 (3B) for natural language generation
* Implement prompt engineering strategies
* Compare Zero-Shot and One-Shot prompting
* Evaluate responses using structured scoring metrics

---

## Technologies Used

* Python
* Ollama (Local LLM Runtime)
* Llama 3.2 (3B Model)
* Hugging Face Datasets
* Requests Library

---

## System Workflow

```
User Query
   ↓
chatbot.py
   ↓
Prompt Template (Zero / One Shot)
   ↓
Ollama API (Localhost)
   ↓
Llama 3.2 Model
   ↓
Generated Response
   ↓
Stored in eval/results.md
```

---

## Folder Structure

```
offline-ecommerce-chatbot-ollama/
│
├── chatbot.py
├── README.md
├── setup.md
├── report.md
│
├── prompts/
│   ├── zero_shot_template.txt
│   └── one_shot_template.txt
│
└── eval/
    └── results.md
```

---

## Working Process

1. A set of customer queries is defined in the script
2. Each query is inserted into prompt templates
3. The script sends a request to the local Ollama server
4. Llama 3.2 generates a response
5. Outputs are logged in `eval/results.md`
6. Responses are manually evaluated

---

## Prompting Strategies

### Zero-Shot Prompting

The model receives only instructions and the query without any examples.

### One-Shot Prompting

A single example is included in the prompt to guide tone, format, and clarity.

---


## Performance Summary

| Method    | Relevance | Coherence | Helpfulness |
| --------- | --------- | --------- | ----------- |
| Zero-Shot | 4.6       | 5.0       | 4.1         |
| One-Shot  | 4.7       | 5.0       | 4.2         |

---

## Insights

* One-Shot prompting produces slightly more structured responses
* Zero-Shot responses are sometimes broader or less specific
* Both methods maintain strong language quality and coherence

---

## Advantages

* Fully offline execution
* No dependency on external APIs
* Enhanced data privacy
* Cost-effective solution

---

## Limitations

* No real-time data access (orders, inventory, etc.)
* Slower inference on CPU systems
* Occasional generic or vague responses

---

## Conclusion

This project shows that Llama 3.2 running locally via Ollama can effectively handle basic customer support tasks while ensuring data privacy. One-shot prompting performs slightly better than zero-shot, producing more consistent and structured responses.


