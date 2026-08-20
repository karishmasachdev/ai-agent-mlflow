# AI Agent Evaluation with MLflow

A hands-on project exploring the development and evaluation of an AI agent using Python, LangChain, Replicate, and MLflow.

## Overview

This project was completed as part of the **Intelligent by Design: Build an AI Agent** lab from IBM/NIIT.

The project focuses on building an LLM-powered AI agent and evaluating its performance across multiple dimensions rather than simply measuring whether it produces an answer.

## What I Built

- Built an AI agent using Python and LangChain
- Integrated an LLM through Replicate
- Implemented agent tools for handling user requests
- Evaluated agent behavior using MLflow
- Examined tool selection and parameter passing
- Evaluated context preservation and response quality
- Applied evaluation metrics for relevance and toxicity

## Technologies

- **Python**
- **LangChain**
- **Replicate**
- **MLflow**
- **IBM Granite**
- **Pandas**

## Agent Evaluation

The agent was evaluated across several aspects of performance, including:

| Evaluation Area | Purpose |
|---|---|
| Tool Selection | Determines whether the agent chooses the appropriate tool |
| Parameter Passing | Evaluates whether the agent provides appropriate tool inputs |
| Context Preservation | Measures how well the agent maintains relevant conversation context |
| Response Accuracy | Evaluates the quality and correctness of responses |
| Relevance | Measures how relevant the generated response is to the user's request |
| Toxicity | Evaluates potentially harmful or inappropriate generated content |

## Project Structure

```text
ai-agent-mlflow/
│
├── AI_Agent_Evaluation_MLflow.ipynb
└── README.md
