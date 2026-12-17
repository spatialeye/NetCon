---
title: Specification
description: Spec of type information of the asset, that provides relevant characteristics of the asset. E.g. for an electric network this could be the core diameter and impedance, for a gas or water network the diameter and resistance, and for a telecom network the light characteristics. If enrichment information has been configured, a whole range of additional specification attributes can be retrieved.
Type: list
Order: 999
Unique: false
permalink:
aliases:
draft: false
date: 2024-09-30
tags:
  - ApiResult
  - Specification
---
# Specification

Type of: _list_

Spec of type information of the asset, that provides relevant characteristics of the asset. E.g. for an electric network this could be the core diameter and impedance, for a gas or water network the diameter and resistance, and for a telecom network the light characteristics. If enrichment information has been configured, a whole range of additional specification attributes can be retrieved.

See also [[../../../5 Configuration/Configuration - 5. Enrichment/Specification Enrichment|Specification Enrichment]].

The API returns one object per row of the specification. See [[../../../5 Configuration/Configuration - 5. Enrichment/Specification Enrichment#More than one row|Specification Enrichment > More than one row]] for the shape of each form.

When the specification string input is parsed, the type of the value is [[../../../5 Configuration/Configuration - 6. Properties/Property Type Determination|determined according to rules]].
