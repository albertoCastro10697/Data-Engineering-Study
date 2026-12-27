# Gen AI Deployment and Monitoring

Deployment makes a model or agent available to an application. Monitoring helps the team inspect its behavior, understand changes over time, and evaluate new versions using production examples.

## Inference modes

| Mode | When to use it | Example |
| --- | --- | --- |
| Batch inference | Process many inputs together, usually on a schedule or as part of a job. | Summarize a day's worth of support tickets. |
| Online inference | Return a response during a user interaction. | Answer a product question in a chatbot. |

## Serving and monitoring on Databricks

| Capability | Role in the course architecture |
| --- | --- |
| Mosaic AI Model Serving | Exposes models or agents through serving endpoints. The course also shows `ai_query` as a way to invoke a serving endpoint in batch workloads. |
| Databricks Apps | Hosts the application interface that users interact with. |
| AI Gateway | Applies controls to inference traffic, such as rate limits, usage tracking, and guardrails. |
| Inference tables | Capture configured endpoint request and response data in Unity Catalog Delta tables for debugging and evaluation. |
| Quality Monitoring | Profiles data in monitored Unity Catalog tables, tracks drift, and provides a dashboard for reviewing changes. |

For the [customer service chatbot](../AI%20Agent%20Development/README.md), serve the agent online and review logged examples where it failed to answer a product question. Add representative cases to the [evaluation dataset](../Gen%20AI%20Evaluation%20and%20Governance/README.md) before comparing versions.

## Agent security

Agent security covers risks such as prompt injection, unsafe content, and disclosure of sensitive data. The course presents several controls that can work together.

- **System prompt rules** define the agent's role and the requests it can handle.
- **Gateway guardrails** can check incoming and outgoing content for safety and personally identifiable information (PII). Depending on the control, detected content can be masked or blocked.
- **Custom guardrails** can classify input before generation and output before delivery. The course uses Llama Guard as an example of a safety classifier.
- **Human review** handles cases that require judgment, including uncertain classifications.
- **Access controls** limit what the agent and its tools can read or modify. For example, the inventory lookup can use read-only access to the tables it needs.

## Databricks AI Security Framework (DASF)

The course groups the framework's 12 components into four areas.

| Area | Components | Example controls |
| --- | --- | --- |
| Data operations | Raw data, preparation, dataset curation, and cataloging | Access control, auditing, encryption, and data lineage |
| Model operations | Algorithms, evaluation, model building, and model management | Experiment tracking, versioning, and audit trails |
| Model deployment | Prompting and RAG, and serving infrastructure | Input validation, rate limits, and traffic monitoring |
| Operations and platform | Monitoring, and platform operations | Environment isolation, role-based access, and secure CI/CD |

## Course materials

- [Gen AI Model Deployment](12_GenAl_Model_Deployment.pdf)
- [AI Agent Security](13_AI_Agent_Security.pdf)
