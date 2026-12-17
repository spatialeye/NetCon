---
title: NetCon Flow Values
description: Encodes the flow as used in NetCon.
permalink:
aliases:
draft: false
date: 2025-04-18
tags:
---
# NetCon Flow Enumerator

Enumerator encoding the flow as used in NetCon.
The definition and contents of the table is standard and cannot be altered.

| FlowType | FlowValue | Description                                                                                                                                                                              |
| -------: | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|        0 | None      | This connection cannot be reached from a source, or the way the barriers are currently operated, there is no flow reaching it.                                                           |
|        1 | Down      | Flow goes in the direction from FromId to ToId.                                                                                                                                          |
|        2 | Up        | Flow goes in the direction from ToId to FromId. This is only possible for bi-directional connections.                                                                                    |
|        3 | Meshed    | Both the FromId and ToId are fed from a source, so the flow can be both ways. A network in which there is redundancy and consumers are fed via different routes, is a meshed network. `` |
|        4 | Violation | Should not occur. A violation is when a connection is uni-directional (it can only transport from FromId to ToId) but it is used the other way round.                                    |
|        8 | No engine | There is no TraceEngine present to compute the flow.                                                                                                                                     |

## Checking the meshed flow

A connection can only be meshed when it lies on a cycle: a ring in the network, or a route between two sources. To check this for a loaded network, set the environment variable `NETCON_CHECK_MESHED_FLOW` to `1` (or `true`) for Spatial Workshop or X&Y Server before it starts. After the flow of the connections is computed, NetCon then logs one line with:

* the number of meshed connections and of connections on a cycle;
* the meshed connections that lie on no cycle. These are errors, and the line is logged as a warning;
* the two-way connections with a flow that lie on a cycle but are not meshed. These are to review, not always errors: a one-way connection, a commodity rule or a [[../../5 Configuration/Configuration - 4. Commodities/Flow Transition Rules|flow transition rule]] in the cycle can stop the flow from coming back. For example, single-phase connections of different phases between the same two nodes form a cycle for the check, but the commodity rules do not let the flow pass from one phase to the other.

The first 20 connection ids of each list are given. The same line is added to the state message of the Directionalize Connections task.

When the network has [[../../5 Configuration/Configuration - 4. Commodities/Flow Transition Rules|flow transition rules]], NetCon logs a second line, from a check that follows them. At each node, the connections are split into groups that may pass flow to each other, and a cycle may only pass the node within one group. A meshed connection whose only cycles pass a blocked transition is then an error in the second line. A node with more than 64 connections is not split.

The check leaves out barring connections, so a cycle closed by an open switch does not count. It ignores the direction of one-way connections and the commodity rules, and the first line also ignores the flow transition rules. These can only remove cycles, so a meshed connection on no cycle is always wrong, but a meshed connection on a cycle is not proven right when such rules apply. Two connections at a node stay in one group when a third connection may pass flow to both, even when the rules block the flow between the two. On a test network of 3.6 million connections, computing the flow took about 11 seconds, the check without the rules 2 to 4 seconds more and the check with 4 rules about 8 seconds more. Leave the variable off in normal use.
