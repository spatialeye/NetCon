---
title: IncludeAlternatives
description: If true, a trace-out also returns the alternative paths to its results, marked as Alternative. These come after the primary results. Default false.
Type: boolean
Order: 999
Mandatory: false
permalink:
aliases:
draft: false
date: 2026-11-26
tags:
  - ApiParameter
  - IncludeAlternatives
---
# IncludeAlternatives

Type of: _boolean_
Unique: __

If true, a trace-out also returns the alternative paths to its results, marked as Alternative. These come after the primary results. Default false.

The alternative paths are available when your NetCon license unlocks them. Without that, a trace that uses this parameter fails with an error.

A trace-out returns the shortest path to each result. Where the network has a second way to reach a result, for example a parallel cable, that way is normally not returned. With `IncludeAlternatives`, the trace also returns these other ways. Each alternative branch holds only the connections not already returned, from the point where it leaves a shortest path up to the point where it joins one again. Its connections have the [[../Results/Connection Or Path Results/TraceMarker|TraceMarker]] `Alternative`.

Alternatives are only marked when the trace has a yield filter, such as [[./YieldPredicate|YieldPredicate]]. Without one, every connection the trace reaches is already a result, so a parallel cable comes back as a normal result, without the `Alternative` marker and without an extra cost.

The alternatives are returned after all primary results. Note:
- [[./MaxResults|MaxResults]] applies to the whole output, so a limit can leave out alternatives.
- A client that stops reading early misses them.

The trace modes Normal, Down and Up all return alternatives. Down and Up only follow the flow; the connections of a mesh have flow in both directions, so these modes find the alternatives through a mesh too. A mesh that is run radially, with an open point that the trace may not pass (for example with `BlockBarring`), gives no alternative.

Without a band, every alternative is returned. Use [[./MaxAlternativeCost|MaxAlternativeCost]] or [[./MaxAlternativeCostRatio|MaxAlternativeCostRatio]] to keep only the alternatives that are not much longer than the shortest path; setting either of them also turns on `IncludeAlternatives`.

Other trace functions ignore `IncludeAlternatives`.

A default can be set in the server settings, see [[../Default parameters in the API|Default parameters in the API]]. It only applies to a trace-out, and `false` in the request switches the defaults off.
