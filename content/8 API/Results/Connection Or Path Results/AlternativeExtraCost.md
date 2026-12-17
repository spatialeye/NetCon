---
title: AlternativeExtraCost
description: The detour of an alternative path, the extra cost compared to the shortest path. Only present on alternative results of a trace with a band.
Type: double
Order: 999
Unique: false
permalink:
aliases:
draft: false
date: 2026-11-26
tags:
  - ApiResult
  - AlternativeExtraCost
---
# AlternativeExtraCost

Type of: _double_

The detour of an alternative path, the extra cost compared to the shortest path. Only present on alternative results of a trace with a band.

The field is only written with [[../../Parameters/MaxAlternativeCost|MaxAlternativeCost]] or [[../../Parameters/MaxAlternativeCostRatio|MaxAlternativeCostRatio]]. When a connection is part of several alternatives, it has the smallest detour. It is a field of the API result and a column of the NetConQL path table. See also [[./AlternativeExtraCostRatio|AlternativeExtraCostRatio]] and [[./TraceMarker|TraceMarker]].
