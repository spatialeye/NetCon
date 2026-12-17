---
title: AssetHierarchyPattern
description: '[[NetConQL - Specification|NetConQL - Specification]] expression for AssetHierarchy properties, with `->` between the level and its property, for example `substation->(id=3 OR id=4) OR installation->id=17`. The dotted form of the AssetHierarchy result itself, such as `substation.id=3`, does not work here. A number in quotes, such as `substation->id="3"`, is text and does not match a numeric id. If enrichment is used, other properties may be added such as the name of a substation, and the expression could be `substation->name=*FIELDS OR installation->id=17`, which matches any connection in a substation whose name ends in FIELDS or in installation 17.'
Type: string
Order: 999
Mandatory: false
permalink:
aliases:
draft: false
date: 2025-01-17
tags:
  - ApiParameter
  - AssetHierarchyPattern
  - AssetHierarchy
---
# AssetHierarchyPattern

Type of: _string_
Unique: __

[[NetConQL - Specification|NetConQL - Specification]] expression for AssetHierarchy properties, with `->` between the level and its property, for example `substation->(id=3 OR id=4) OR installation->id=17`. The dotted form of the AssetHierarchy result itself, such as `substation.id=3`, does not work here. A number in quotes, such as `substation->id="3"`, is text and does not match a numeric id. If enrichment is used, other properties may be added such as the name of a substation, and the expression could be `substation->name=*FIELDS OR installation->id=17`, which matches any connection in a substation whose name ends in FIELDS or in installation 17.
