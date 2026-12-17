---
title: ConnectionIds
description: A list of unique identifiers of connections in the network. Every Id matches exactly one NetConConnection. If this parameter is provided, other match parameters are ignored, since they have no added value in specifying a connection. In a POST body, give a JSON array, such as `[1,2,3]`. In a GET query string, repeat the key for every id, such as `ConnectionIds=1&ConnectionIds=2`. A comma-separated string such as `"1,2,3"` is refused with a 400 (Bad Request).
Type: long[]
Order: 10
Mandatory: false
permalink: Parameters/ConnectionIds
aliases:
draft: false
date: 2024-11-19
tags:
  - ApiParameter
  - ConnectionId
  - ConnectionIds
---
# ConnectionIds

Type of: _long[]_
Mandatory: __

A list of unique identifiers of connections in the network. Every Id matches exactly one NetConConnection. If this parameter is provided, other match parameters are ignored, since they have no added value in specifying a connection. In a POST body, give a JSON array, such as `[1,2,3]`. In a GET query string, repeat the key for every id, such as `ConnectionIds=1&ConnectionIds=2`. A comma-separated string such as `"1,2,3"` is refused with a 400 (Bad Request).
