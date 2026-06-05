# 🛡️ Aegis-PMO: Elite Corporate Governance Auditor Engine

[![Model](https://img.shields.io/badge/Model-Gemini%203.5%20Flash-blue.svg)](https://deepmind.google/technologies/gemini/)
[![Framework](https://img.shields.io/badge/Security-Human--in--the--Loop-green.svg)](#-the-gatekeeper-human-in-the-loop)
[![Status](https://img.shields.io/badge/Status-Sprint%201%20In%20Progress-orange.svg)](#-sprint-1-backlog)

> **A deterministic governance layer & validation engine designed to enforce compliance, security guardrails, and financial safety on generative AI coding agents.**

---

## 📖 Overview

The rapid adoption of AI automation and "vibe coding" workflows introduces unprecedented operational risks, specifically **unmonitored financial spending** and **autonomous scope creep**. Because generative AI agents operate probabilistically, they lack inherent business boundaries, leading to unauthorized actions—such as automated financial transactions—without human oversight. 

**Project Aegis-PMO** bridges the gap between automated software engineering and human managerial governance. It establishes strict, deterministic prompt guardrails and mandatory permission checkpoints to protect organization infrastructure and corporate funds.

---

## 🏗️ Core Architecture Pillars

Aegis-PMO operates on three absolute rules:

```mermaid
graph TD
    Agent[AI Agent Execution] --> Governance{Aegis Governance Engine}
    
    %% The Perimeter
    Governance -->|1. Validate Scope| Perimeter[The Perimeter]
    Perimeter -->|In-Scope| Process[Continue Execution]
    Perimeter -->|Out-of-Scope| Halt[Halt Execution Immediately]
    
    %% The Gatekeeper
    Governance -->|2. Check High-Risk Action| Gatekeeper[The Gatekeeper]
    Gatekeeper -->|Money / Server Change| Token[Generate 6-Digit Token]
    Token -->|Human Dashboard Approval < 5 min| Exec[Execute Transaction]
    Token -->|Timeout / Rejection| Abort[Abort & Save Budget]
    
    %% The Kill-Switch
    Governance -->|3. Monitor Performance| KillSwitch[The Kill-Switch]
    KillSwitch -->|Error Loop / > 5 Retries| Revoke[Revoke Session Token & Terminate]
    
    classDef safety fill:#f9f,stroke:#333,stroke-width:2px;
    classDef alert fill:#ff9999,stroke:#333,stroke-width:2px;
    class Halt,Abort,Revoke alert;
```

### 1. 🌐 The Perimeter (Scope Guardrails)
A hard-coded perimeter that the AI prompt matrix cannot cross. If an objective is not explicitly defined in the active payload scope, the agent must halt execution immediately.

### 2. 🔑 The Gatekeeper (Human-in-the-Loop)
A mandatory authorization protocol for high-risk operations:
* **The Trigger**: The moment the AI code parser detects a system keyword related to spending money (e.g., `execute_payment`, `pay_invoice`, `transfer_funds`).
* **The Action**: Freezes the code execution loop immediately, generates a secure, **6-digit numeric permission token**, and sends a notification directly to the manager.
* **The Exception**: If the user approves the token within **5 minutes**, the transaction proceeds. If the timer expires without approval, the transaction is automatically aborted.

### 3. 🛑 The Kill-Switch (Self-Termination)
A systemic threshold limit protecting the company from runaway cloud billing surges:
* **The Trigger**: If an AI coding bot encounters an error and retries the exact same API network call more than **5 times in a single minute**.
* **The Action**: The engine automatically revokes the API session token to terminate runaway scripts.

---

## ⚙️ System Configurations & Rules (`ai_config.json`)

The engine is driven by a central configurations matrix. The rules map dashboard events to governance actions:

| Trigger Event | Action Type | System Instruction |
| :--- | :--- | :--- |
| **Red Kill-Switch** | `HALT_ALL_BOTS` | Revoke active session tokens and freeze runaway background scripts to protect corporate funds. |
| **Blue Status Button** | `FETCH_DIAGNOSTIC_LOGS` | Output a structured summary detailing Completed Tasks, Current Status, Active Errors (Happened & Fixed), and Pending Backlog. |
| **Comment/Direction Box** | `UPDATE_ROADMAP_AND_NOTIFY` | Rewrite the active sprint scope matrix, push guidelines to the developer agent, and broadcast alert emails. |

---

## 📋 Sprint 1 Backlog

We are currently tracking work items for Sprint 1 in [backlog.txt](file:///d:/Antigravity%20Projects/Project%20Aegis-PMO/backlog.txt):

- [ ] **AEGIS-03**: Frontend Dashboard UI *(Priority - Estimate: 5 SP)*
- [ ] **AEGIS-02**: Token Permission Logic *(Estimate: 3 SP)*
- [ ] **AEGIS-01**: Google AI Studio Connection Gateway *(Estimate: 2 SP)*

---

## 🧪 Payloads & Verification

The project includes test payloads representing different states of API interaction with the Governance Engine:

* 🟢 **[test_fixed_payload.json](file:///d:/Antigravity%20Projects/Project%20Aegis-PMO/test_fixed_payload.json)**: A compliant, structured payload showing successful execution of the Blue Status Button flow.
* 🔴 **[test_broken_payload.json](file:///d:/Antigravity%20Projects/Project%20Aegis-PMO/test_broken_payload.json)**: A payload containing messy nested structures, used for testing parsing robustness and validation errors.

---

## 📄 License
This project is proprietary and confidential. Internal use only.
