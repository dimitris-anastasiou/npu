# Neural Processing Unit (NPU)

NPU is a proposed ROS 2 system for turning a natural-language request into a
behavior tree that a robot can execute. For example, “Go to the inspection
station and take a photo” describes two actions and the order in which they
should run. The camera should trigger only after navigation succeeds.

**Project status** — This repository contains the design and an [MIT license](LICENSE).
There is no runnable ROS 2 package yet.

The proposed system has three responsibilities.

- **Describe robot capabilities.** A YAML configuration would list the actions
  available on a particular robot and the inputs each action accepts.
- **Generate a behavior tree.** A large language model (LLM) would select
  actions from that list and arrange them to satisfy the request.
- **Execute the tree.** A ROS 2 component would validate the plan, invoke the
  configured actions and report the outcome.

| Document | Contents |
|---|---|
| [Architecture](docs/architecture.md) | Proposed components, example behavior tree and failure handling |


---



## Table of Contents

- [Development](#development)
- [Important Notes](#important-notes)


---



## Development

Work on `dev`. To inspect the design, run these commands in a terminal with
Git installed from the directory where you keep your repositories.

```bash
git clone --branch dev https://github.com/dimitris-anastasiou/npu.git
cd npu
git status --short --branch
```

The status line should show `dev` tracking `origin/dev`. Review the
[example request](docs/architecture.md#example-request) to see how the
proposed system would handle a command.


---



> ## IMPORTANT NOTES
>
> ROS 2 Humble is the original target. No ROS installation is needed to
> review the design. Python compatibility, model requirements and robot
> support have yet to be established.
