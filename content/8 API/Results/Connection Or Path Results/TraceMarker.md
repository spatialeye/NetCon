---
title: TraceMarker
description: The special role of this connection in the trace results, as the marker name, for example 'Start', 'Stop', 'Yield', 'MakeBarring', 'MakeConducting' or 'Alternative'. Combined markers are separated by a comma, for example 'Yield, Alternative'. Absent when the connection has no special role.
Type: string
Order: 999
Unique: false
permalink:
aliases:
draft: false
date: 2025-06-05
tags:
  - ApiResult
  - TraceMarker
---
# TraceMarker

Type of: _string_

The special role of this connection in the trace results, as the marker name, for example 'Start', 'Stop', 'Yield', 'MakeBarring', 'MakeConducting' or 'Alternative'. Combined markers are separated by a comma, for example 'Yield, Alternative'. Absent when the connection has no special role.

See also [[../../../6 Use/Enumerators/NetCon TraceMarker Enumerator|NetCon TraceMarker Enumerator]] for all markers and their numeric values. 'Alternative' marks the connections of an alternative path, see [[../../Parameters/IncludeAlternatives|IncludeAlternatives]]. The values 'make barring' and 'make conducting' indicate for the network operator what to do with an [[../../../6 Use/NetCon Portal/NetCon Portal - 3.1 Outage Impact Analysis|NetCon Portal - 3.1 Outage Impact Analysis]].
