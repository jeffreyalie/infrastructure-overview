### The Computer Analogy for LLMs

| AI Component | Computer Part | What it handles |
| :---- | :---- | :---- |
| Reasoning Engine | CPU / GPU | The actual processing power and logic. |
| Context Window | RAM | The data currently being discussed/analyzed. |
| Parametric KB | ROM / Firmware | The hard-coded "skills" learned during training. |
| Non-Parametric handled via RAG (Retrieval-Augmented Generation). RAG / Database | SSD / Hard Drive | Long-term storage of files the AI can "look up." |

| Component | Example | Role |
| :---- | :---- | :---- |
| **The Brain** | **Gemma 4** | The Reasoning Engine \+ Parametric Knowledge. |
| **The Loader** | **LM Studio / Llama.cpp** | The hardware-software bridge that runs the brain. |
| **The Agent** | **CrewAI / AutoGen / Your Script** | The logic that tells the brain: "Go check the ESXi logs, then write a summary, then email the team." |

