# Dashboard Kaptain Agent Network Policy

A NetworkPolicy that lets the [Kaptain dashboard agent](https://github.com/kube-kaptain/dashboard-kaptain-agent)
reach the workloads in its namespace.


## Read This First

**Use this only in a namespace where every pod is already isolated for
ingress**, for example one with a default deny policy.

A NetworkPolicy does two things to each pod it selects. It allows what it
names, and it denies all other ingress that no policy names. This policy
selects every pod in the namespace, because the agent tries every workload.

- **Where every pod is isolated already,** it only adds one more thing that is
  allowed: the agent. Nothing else changes.
- **Where pods are open,** it isolates them. Every workload in the namespace
  stops taking connections from anything but the agent. That is an outage.

If you are not sure which of those your namespace is, do not use this.


## Why It Exists

The agent tries each workload's Service: it opens a TCP connection to each
port and closes it again, sending nothing. A workload whose pods are ready and
whose Service takes no connection shows on the dashboard as not reachable.

In a namespace that denies ingress by default the agent is denied too, and
every workload would read as not reachable. The agent checks for that when it
starts. If a workload is closed to it, it does not start, and says so. This
policy is what opens them.

It does not ship with the agent, for the reason above: an environment has to
choose it.


## What It Allows

| From                                  | To                        | Ports   |
|---------------------------------------|---------------------------|---------|
| The agent's pods, in this namespace   | Every pod in the namespace | Any TCP |

The agent's pods are found by the label
`kaptain.org/project-name: dashboard-kaptain-agent`.


## Usage

List [dashboard-kaptain-agent-with-network-policy-product](https://github.com/kube-kaptain/dashboard-kaptain-agent-with-network-policy-product)
in the environment's contents in place of the bare agent. It holds the agent
and this policy together.


## Structure

- `KaptainPM.yaml` - build configuration
- `src/kubernetes/networkpolicy.yaml` - the policy
