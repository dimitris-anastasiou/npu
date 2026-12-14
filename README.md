# Neural Processing Unit (NPU)

NPU is a ROS 2 system for turning a natural-language request into a
behavior tree that a robot can execute. For example, “Go to the inspection
station and take a photo” describes two actions and the order in which they
should run. The camera should trigger only after navigation succeeds.

The system has three responsibilities.

- **Describe robot capabilities.** A YAML configuration would list the actions
  available on a particular robot and the inputs each action accepts.
- **Generate a behavior tree.** A large language model (LLM) would select
  actions from that list and arrange them to satisfy the request.
- **Execute the tree.** A ROS 2 component would validate the plan, invoke the
  configured actions and report the outcome.

| Document | Contents |
|---|---|
| [Architecture](docs/architecture.md) | Proposed components, example behavior tree and failure handling |


