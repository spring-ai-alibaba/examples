# Spring AI Alibaba framework examples

These examples use Spring AI Alibaba and Spring AI Alibaba Extensions 2.1.0.1, Spring AI 2.1.0, and Spring Boot 4.2.0. Each module resolves its framework dependencies from Maven Central and can be built independently with Maven and JDK 17 or later. [Spring AI Alibaba release](https://github.com/alibaba/spring-ai-alibaba/releases/tag/v2.1.0.1)

For AgentScope 2.x handoffs, graph engineering, and Durable tasks, see the [preview examples](preview/). They have a separate Maven build because they require development artifacts.

From the repository root, build and test all 16 modules:

```sh
mvn -f framework-examples/pom.xml clean verify
```

To run a single example, select its POM. For example, set `AI_DASHSCOPE_API_KEY` and start the chatbot:

```sh
mvn -f framework-examples/chatbot/pom.xml spring-boot:run
```

Open `http://localhost:8080/chatui/index.html` to chat. Each example documents its model credentials and any additional services it needs.

| Topic | Examples |
| --- | --- |
| Agent applications | [Chatbot](chatbot/), [Deep Research](deepresearch/), [Bailian RAG](bailian-rag/) |
| Multi-agent orchestration | [Pipeline](multiagent-patterns/pipeline/), [Routing](multiagent-patterns/routing/), [Supervisor](multiagent-patterns/supervisor/), [Subagent](multiagent-patterns/subagent/), [Skills](multiagent-patterns/skills/), [Workflow](multiagent-patterns/workflow/) |
| Handoffs | [Single agent](multiagent-patterns/handoffs-singleagent/), [Multiple agents](multiagent-patterns/handoffs-multiagent/), [AgentScope](agentscope/handoffs/) |
| Graphs and tutorials | [Graph engineering](graphengineering/), [Documentation examples](documentation/) |
| Media | [Multimodal](multimodal/), [Voice agent](voice-agent/) |

The documentation module also includes three source examples under `src/preview/java`. These follow the upstream layout and sit outside the release build.
