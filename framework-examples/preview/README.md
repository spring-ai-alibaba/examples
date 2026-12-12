# AgentScope 2.x and Durable examples

These examples use Spring AI Alibaba `2.1.0.2-SNAPSHOT`. For the published Spring AI Alibaba release, see the [framework examples](../).

| Example | What to try |
| --- | --- |
| [Agent handoffs](agentscope/handoffs/) | Transfer a conversation between Spring AI Alibaba and AgentScope agents. Running the application requires a DashScope key. |
| [Graph engineering](graphengineering/) | Run a refund decision offline with ReActAgent and HarnessAgent, or route issues through a graph. |
| [Durable refunds](agentscope/durable/) | Pause and resume a refund with SQLite and file checkpoints. The tests also exercise the HTTP gateway on loopback. |

Use JDK 17 or later and Maven 3.9+. First [install the development starters and their dependencies](https://github.com/spring-ai-alibaba/saa-spring-boot-starters#build-all-modules). From the root of this examples repository, run the following command without a model key.

```sh
mvn -f framework-examples/preview/pom.xml clean verify
```

The native examples use AgentScope 2.0.5. The Durable example uses AgentScope 2.1.0-beta2 in a separate module. Its optional `saa-adapter` profile requires additional development artifacts and is excluded from this build.
