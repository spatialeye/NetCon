---
title: MaxAlternativeCost
description: Returns only the alternative paths whose detour costs at most this much more than the shortest path. Use 0 to keep only routes of equal cost. Empty (default) means no band. Turns on IncludeAlternatives.
Type: double
Order: 999
Mandatory: false
permalink:
aliases:
draft: false
date: 2026-11-26
tags:
  - ApiParameter
  - MaxAlternativeCost
---
# MaxAlternativeCost

Type of: _double_
Unique: __

Returns only the alternative paths whose detour costs at most this much more than the shortest path. Use 0 to keep only routes of equal cost. Empty (default) means no band. Turns on IncludeAlternatives.

The alternative paths are available when your NetCon license unlocks them. Without that, a trace that uses this parameter fails with an error.

See [[./IncludeAlternatives|IncludeAlternatives]] for what an alternative is. The detour of an alternative is the cost of reaching the connection where it joins a shortest path, along the alternative, minus the cost of the shortest path to that connection. An alternative is kept when its detour is at most `MaxAlternativeCost`.

Each alternative result then also has [[../Results/Connection Or Path Results/AlternativeExtraCost|AlternativeExtraCost]] and [[../Results/Connection Or Path Results/AlternativeExtraCostRatio|AlternativeExtraCostRatio]].

Notes:
- Only a trace-out supports a band. Another trace function fails with a message.
- Use either `MaxAlternativeCost` or [[./MaxAlternativeCostRatio|MaxAlternativeCostRatio]], not both. A negative value also fails.
- [[./MaxCost|MaxCost]] applies to the alternative branch, up to where it joins a shortest path again: a branch that goes beyond it is not returned. The route through the branch to a result further on can cost more than `MaxCost`. For example, with `MaxCost` 7, a result at cost 6 and a branch with a detour of 2, the alternative is returned although its route to the result costs 8.

A default can be set in the server settings, see [[../Default parameters in the API|Default parameters in the API]]. It only applies to a trace-out. A band in the request replaces both band defaults.
