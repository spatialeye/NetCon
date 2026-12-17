---
title: AlternativeExtraCostRatio
description: The detour of an alternative path divided by the cost of the most expensive result of the trace. Only present on alternative results of a trace with a band.
Type: double
Order: 999
Unique: false
permalink:
aliases:
draft: false
date: 2026-11-26
tags:
  - ApiResult
  - AlternativeExtraCostRatio
---
# AlternativeExtraCostRatio

Type of: _double_

The detour of an alternative path divided by the cost of the most expensive result of the trace. Only present on alternative results of a trace with a band.

The field is only written with [[../../Parameters/MaxAlternativeCost|MaxAlternativeCost]] or [[../../Parameters/MaxAlternativeCostRatio|MaxAlternativeCostRatio]]. The ratio is the extra cost divided by the cost of the most expensive result of the trace, as for [[../../Parameters/MaxAlternativeCostRatio|MaxAlternativeCostRatio]]. It is a field of the API result and a column of the NetConQL path table. See also [[./AlternativeExtraCost|AlternativeExtraCost]].
