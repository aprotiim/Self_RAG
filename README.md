# 🧠 Self-RAG: A Self-Reflective Retrieval-Augmented Generation System

> *“Most RAG systems retrieve, generate, and stop.  
This one **thinks before retrieving, questions its evidence, and verifies its own answers.**”*

---

## 🚀 Overview

This project implements **Self-RAG (Self-Reflective Retrieval-Augmented Generation)** — a system where the LLM:

- Decides **whether retrieval is needed**
- Evaluates **retrieved documents**
- Checks if its response is **grounded**
- Ensures it actually **answers the question**

Instead of blindly trusting retrieval, the system introduces **decision-making + self-evaluation loops**.

---

## ❗ Why Basic RAG Fails

Traditional RAG systems suffer from 3 critical issues:

### 1. ❌ Unnecessary Retrieval
- Retrieves even for simple questions
- Adds noise instead of value

### 2. ❌ Blind Trust in Documents
- Assumes retrieved chunks are always relevant
- No filtering or validation

### 3. ❌ No Self-Verification
- Doesn’t check hallucinations
- Doesn’t verify if the answer is correct or useful

---

## 🧪 Failure Cases (From This Project)

### 🔹 Case 1: Unnecessary Retrieval

**Question:**  
> “How many seconds are there in a minute?”

**Retrieved Chunks:**
- “A minute equals 60 seconds” ✅  
- “A minute can colloquially mean a short time” ❌  
- “Concept of time evolved historically” ❌  

**Generated Answer:**  
> “A minute typically consists of about 60 seconds, depending on context.”

⚠️ Problem:
- Retrieval introduced noise  
- LLM became uncertain for a simple fact  

---

### 🔹 Case 2: Blind Trust in Retrieval

**Question:**  
> “What causes diabetes?”

**Retrieved Chunks:**
- Definition of diabetes  
- General info about blood sugar  

⚠️ Problem:
- Chunks are *related* but don’t directly answer causation  
- System confuses **relevance with usefulness**

---

### 🔹 Case 3: Hallucination (No Grounding Check)

**Question:**  
> “What are the side effects of Drug X?”

**Retrieved Info:**  
- Mild dizziness and nausea  

**Generated Answer:**  
> Adds fatigue, headaches, etc.

⚠️ Problem:
- LLM mixes parametric knowledge + retrieved docs  
- Produces **hallucinated additions**

---

### 🔹 Case 4: Doesn’t Answer the Question

**Question:**  
> “Why does ice float on water?”

**Retrieved Chunk:**  
> “Ice is the solid form of water.”

**Generated Answer:**  
> “Ice is the solid form of water at low temperature.”

⚠️ Problem:
- Response is factually correct  
- But **does NOT answer the question**

---

## 💡 What is Self-RAG?

Self-RAG solves all 4 problems by introducing **self-reflection checks**.

The system explicitly asks:

- ❓ Should retrieval happen? *(Case 1)*
- ❓ Are retrieved documents relevant? *(Case 2)*
- ❓ Is the answer grounded in documents? *(Case 3)*
- ❓ Does the answer actually solve the query? *(Case 4)*

---

## 🧠 Core Decision Modules

| Module | Purpose | Fixes |
|--------|--------|------|
| `decide_retrieve` | Should we retrieve? | Case 1 |
| `is_relevant` | Are docs useful? | Case 2 |
| `is_supported` | Is answer grounded? | Case 3 |
| `is_useful` | Does answer solve query? | Case 4 |

---

## 🧱 System Architecture

```mermaid
flowchart TD
    A[Start] --> B[Decide Retrieve]

    B -->|No| C[Generate Direct Answer]
    B -->|Yes| D[Retrieve Documents]

    D --> E[Check Relevance]

    E -->|No| F[Rewrite Query]
    F --> D

    E -->|Yes| G[Generate from Context]

    G --> H[Check Grounding]

    H -->|No| I[Revise Answer]
    I --> H

    H -->|Yes| J[Check Usefulness]

    J -->|No| F
    J -->|Yes| K[Final Answer]

    I --> L[No Answer Found]
    L --> K
