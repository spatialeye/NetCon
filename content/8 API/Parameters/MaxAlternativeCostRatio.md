---
title: MaxAlternativeCostRatio
description: Returns only the alternative paths whose detour is at most this fraction of the cost of the most expensive result, for example 0.1 for 10 percent. Use 0 to keep only routes of equal cost. Empty (default) means no band. Turns on IncludeAlternatives.
Type: double
Order: 999
Mandatory: false
permalink:
aliases:
draft: false
date: 2026-11-26
tags:
  - ApiParameter
  - MaxAlternativeCostRatio
---
# MaxAlternativeCostRatio

Type of: _double_
Unique: __

Returns only the alternative paths whose detour is at most this fraction of the cost of the most expensive result, for example 0.1 for 10 percent. Use 0 to keep only routes of equal cost. Empty (default) means no band. Turns on IncludeAlternatives.

The alternative paths are available when your NetCon license unlocks them. Without that, a trace that uses this parameter fails with an error.

This is the relative form of [[./MaxAlternativeCost|MaxAlternativeCost]]: the band is `MaxAlternativeCostRatio` times the cost of the most expensive result of the trace (the start connections do not count). See [[./MaxAlternativeCost|MaxAlternativeCost]] for the detour, the extra result fields and the notes, which apply here too.

The ratio is relative to the most expensive result of the whole trace, not to the shortest path that an alternative bypasses. So one band applies to every alternative. For example, with results at cost 10 and at cost 200 and a ratio of 0.1, the band is 20 for every alternative, also for an alternative near the result at cost 10. A ratio of 0.1 therefore does not mean "at most 10 percent longer than the shortest path to this result".

Use either `MaxAlternativeCostRatio` or [[./MaxAlternativeCost|MaxAlternativeCost]], not both.

A default can be set in the server settings, see [[../Default parameters in the API|Default parameters in the API]]. It only applies to a trace-out. A band in the request replaces both band defaults.
