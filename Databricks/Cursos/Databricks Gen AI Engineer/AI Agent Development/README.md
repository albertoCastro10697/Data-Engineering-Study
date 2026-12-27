# AI Agent Development

An AI agent uses a language model to decide what to do next, call tools, and use the results to complete a task. This module covers the parts of an agent, common design patterns, and a customer service chatbot.

## Agent components

| Component | Role | Example |
| --- | --- | --- |
| Language model | Interprets the request and decides whether to answer or call a tool. | Recognizes that a customer wants to buy a product. |
| Tools | Retrieve information or perform specific actions. Tool descriptions and parameters help the model select the right tool. | Search a vector store, run a SQL lookup, or call an API. |
| Memory | Keeps conversation state across turns and separates concurrent sessions. | Store messages, roles, timestamps, and session IDs in Databricks Lakebase, the managed PostgreSQL database discussed in the course. |

In a tool call, the model selects a tool and supplies its arguments. The application executes the call and passes the result back to the agent, which can answer or take another action.

## Agent design patterns

| Pattern | How it works | Example |
| --- | --- | --- |
| ReAct | The agent takes an action, observes the result, and uses it to choose the next action. | If a product is out of stock, suggest another option and check its availability. |
| Plan and execute | A planner creates a task list. An executor carries it out, and the plan can be revised based on the results. | Look up a product, check stock, and prepare a checkout link if inventory is available. |
| Multi-agent collaboration | Specialized agents handle different parts of the task, with coordination when needed. | A coordinator routes product questions to a retrieval agent and purchase requests to an inventory agent. |

## Customer service chatbot

The course scenario starts with **intent classification**. The intent determines which data source the chatbot uses.

1. **Product inquiry.** Retrieve relevant product information from a vector store and use it to answer the question. See the [RAG module](../Retrieval%20Augmented%20Generation%20-%20RAG/README.md).
2. **Product purchase.** Look up the product in the products table, then check the stock table. Redirect the customer to payment if the item is available. If it is unavailable, suggest an adjustment and check inventory again.

## Agent lifecycle with MLflow

An authoring framework such as LangChain, LlamaIndex, or the OpenAI Agents SDK helps implement the agent. The course introduces MLflow's `ResponsesAgent` as a common interface for packaging and logging an agent. MLflow also supports tracking experiments, versioning models, evaluating behavior, and monitoring results.

## Course materials

- [AI Agents](09_AI_Agents.pdf)
- [Scenario Walkthrough](10_Scenario_Walkthrough.pdf)
