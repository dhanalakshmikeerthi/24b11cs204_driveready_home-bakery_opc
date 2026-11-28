
# Day 5 – Memory, RAG & Knowledge

## 📚 Overview

Day 5 focuses on how an AI agent can remember conversations, store customer information, retrieve relevant knowledge, and answer questions using **RAG (Retrieval-Augmented Generation)**.

The main idea is:

> **Don't give the AI everything. Give it the right information at the right time.**

---

## 🧠 Day 5 Concepts

| Idea | One Line | Analogy |
|---|---|---|
| **Three kinds of memory** | Conversation, customer, knowledge | Notepad, register, policy file |
| **Threads** | Checkpointer + one `thread_id` per conversation | Email threads |
| **Not everything in the prompt** | Search first, send only what's relevant | An index, not the whole library |
| **Embeddings** | Text → numbers; similar meaning → nearby numbers | Supermarket shelves |
| **Vector database** | Store texts and find closest by meaning | A librarian who knows every book |
| **Chunking** | One idea per chunk with small overlap | Neat cake slices |
| **RAG** | Retrieve → augment → generate; "not found" is allowed | Open-book exam, no bluffing |
| **Sign-off** | Brain, instructions, tools, memory, knowledge, tests | Employee after probation |

---

# 1. Three Kinds of Memory

An AI agent can use different types of memory.

### 1. Conversation Memory

Stores information from the current conversation.

**Example:**

```text
Customer: I want a chocolate cake.
Customer: Make it eggless.
```

The agent remembers that the customer wants an **eggless chocolate cake**.

**Analogy:** 📝 Notepad

---

### 2. Customer Memory

Stores useful information about a customer across conversations.

**Example:**

```text
Customer Name: Ravi
Favorite Cake: Chocolate
Preference: Eggless
```

**Analogy:** 📒 Customer register

---

### 3. Knowledge Memory

Stores stable information about the business or application.

**Example:**

```text
Chocolate Cake → ₹500
Opening Time → 9 AM
Delivery Policy → Delivery available within 10 km
```

**Analogy:** 📄 Policy file

---

# 2. Threads

A **thread** represents one conversation.

A checkpointer can save the state of a conversation, while a `thread_id` identifies that conversation.

### Example

```text
thread_id = "customer_101"
```

The agent can continue the same conversation later.

### Analogy

📧 **Email thread**

When you reply to an email, the previous messages belong to the same thread.

---

# 3. Not Everything Goes Into the Prompt

A common mistake is putting the
