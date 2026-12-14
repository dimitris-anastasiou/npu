# Proposed NPU architecture

This design describes how NPU could translate a request into a behavior tree
and use ROS 2 to execute it. See the [README](../README.md) for project status
and the development branch.


---



## Table of Contents

- [Components](#components)
- [Example Request](#example-request)
- [Failure Handling](#failure-handling)
- [Open Decisions](#open-decisions)
- [Important Notes](#important-notes)


---



## Components

The central design question is how to keep a natural-language request portable
when robots expose different ROS 2 interfaces. The proposed boundary is a list
of named capabilities. The planner would use those names, while the executor
would resolve each name to the interface configured for the robot.

| Component | Input | Responsibility |
|---|---|---|
| Capability loader | Robot-specific YAML file | Read action names, accepted arguments and ROS 2 interface mappings. |
| Planner | User request and available capabilities | Ask the LLM for a candidate behavior tree. |
| Validator | Candidate tree and capability definitions | Check the tree structure, action names and arguments before execution. |
| Executor | Validated tree | Dispatch actions through ROS 2 and propagate their outcomes through the tree. |


---



## Example Request

Consider a robot with a navigation capability, a camera and a known destination
called the inspection station. A user asks it to go to that station and take a
photo. One candidate tree is a sequence with two children.

```text
Sequence
├── Navigate to the inspection station
└── Take a photo
```

A sequence runs its children in order. While navigation is running, the camera
waits. If navigation succeeds, the executor requests a photo. The sequence
succeeds only when the camera reports success.

The diagram illustrates control flow. It does not define a file format or
ROS 2 action names.


---



## Failure Handling

The example gives concrete acceptance criteria for a future implementation.

| Condition | Expected behavior |
|---|---|
| The robot has no camera capability | Reject the complete plan before starting navigation. |
| The destination is unknown | Request a valid destination before dispatching a goal. |
| Navigation fails | Report the navigation failure and skip the photo. |
| The camera fails after arrival | Report that the robot arrived but the photo failed. |
| Both actions succeed | Report completion of the sequence. |

These cases distinguish a plan the robot cannot perform from an action that
fails while the robot is carrying out an accepted plan.


---



## Open Decisions

- Which YAML fields define an action, its argument types and its ROS 2 mapping?
- Which behavior tree format and execution library will the planner and executor share?
- How will the executor handle cancellation, timeouts and a lost connection to a running action?
- Which simulator and robot configuration will provide the first repeatable test?


---



> ## IMPORTANT NOTES
>
> The example describes intended behavior. No planner, validator, executor
> or simulator has been tested in this repository. Checking a tree against a
> capability list alone cannot establish that a physical action is safe.
