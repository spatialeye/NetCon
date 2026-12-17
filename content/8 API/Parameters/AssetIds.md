---
title: AssetIds
description: A list of AssetIds of one or more of the NetConConnections that must be matched exactly. In a POST body, give a JSON array, such as `[1,2,3]`. In a GET query string, repeat the key for every id, such as `AssetIds=1&AssetIds=2`. A comma-separated string such as `"1,2,3"` is refused with a 400 (Bad Request).
Type: long[]
Order: 20
Mandatory: false
permalink: Parameters/AssetIds
aliases:
draft: false
date: 2024-11-19
tags:
  - ApiParameter
  - AssetId
  - AssetIds
---
# AssetIds

Type of: _long[]_
Mandatory: __

A list of AssetIds of one or more of the NetConConnections that must be matched exactly. In a POST body, give a JSON array, such as `[1,2,3]`. In a GET query string, repeat the key for every id, such as `AssetIds=1&AssetIds=2`. A comma-separated string such as `"1,2,3"` is refused with a 400 (Bad Request).
