<div align="center">

<img src="./ai-agent-banner.gif" alt="Swastik Thakur | AI engineer in Bengaluru. Voice agents, conversational AI, and image generation: a spoken request becomes a chat reply and a forest poster." width="860">

[**LinkedIn**](https://www.linkedin.com/in/swastik-thakur0727/) · [**Repositories**](https://github.com/Swastikthakur?tab=repositories) · [**Explore the AI Workbench**](https://swastikthakur.github.io/Swastikthakur/)

</div>

## Test your voice workflow before it touches a CRM

[**CallTrace Lab**](https://github.com/Swastikthakur/calltrace-lab) is a Python tool for replaying voice webhooks. It shows what happens when events arrive twice, out of order, or not at all. It runs locally with synthetic data, proposes actions without sending them, and never places a call.

The idea came from building an outbound voice workflow that handled **100,000+ calls** at work. That number is from the original workflow, not from the lab.

[Run the demo](https://github.com/Swastikthakur/calltrace-lab#demo) · [Try the callback replay](https://swastikthakur.github.io/voice-ai-workflow/)

## What I build

I’m an AI engineer in Bengaluru. I work across **computer vision, image recognition and generation, voice AI, chatbots, and workflow automation**. I like taking a model out of a notebook and wiring it into a product people can actually use.

| Project | What I worked on |
| :--- | :--- |
| **Wildlife monitoring** | Object detection and classification on forest CCTV footage. I used YOLOv8 and FP16 inference to make the system faster. |
| **Voice AI and workflow automation** | Queue-based calling with retries, human handoffs, and webhook updates to the CRM. |
| **[AmbuSwift](https://github.com/Swastikthakur/AMBUSWIFT)** | A React Native ambulance dispatch project with live location updates, role-based dashboards, and SMS alerts. |

**Tools I reach for:** Python, FastAPI, PyTorch, OpenCV, Node.js, React Native, AWS, Docker, and n8n.

## Featured project: Voice AI Workflow

An n8n workflow that turned call outcomes into retry decisions, human handoffs, and CRM updates. **100,000+ calls handled historically** (self-reported). The live integration is paused. The public replay uses synthetic events and cannot place calls.

<img src="./voice-workflow-conversation.gif" alt="Fictional callback scenario: a voice agent asks if now is a good time. The caller is in a meeting and requests a later call. The agent acknowledges; n8n records the callback outcome in the CRM." width="900">

[Try the replay](https://swastikthakur.github.io/voice-ai-workflow/) · [View the n8n workflow and tests](https://github.com/Swastikthakur/voice-ai-workflow)

## Try the work

Open the [**AI Workbench**](https://swastikthakur.github.io/Swastikthakur/) to try three interactive simulations. They use synthetic examples, not live services or employer data.

<details>
<summary><strong>Voice AI</strong> · Try a callback, a handoff, or an opt-out</summary>

Pick a sample caller response to see which action the workflow takes and why.

</details>

<details>
<summary><strong>Computer vision</strong> · Move the confidence threshold</summary>

Change the cutoff on a sample wildlife scene to see which detections survive filtering.

</details>

<details>
<summary><strong>Chatbot automation</strong> · Choose a support message</summary>

See when a bot can provide a resource, when it should decline to guess, and when it should hand off to a person.

</details>

[**Bonus: Play Snake**](https://swastikthakur.github.io/Swastikthakur/snake.html) · A tiny browser game, separate from the workbench.
