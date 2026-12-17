---
title: Default parameters in the API
description:
permalink:
aliases:
draft: false
date: 2024-09-30
tags:
---
# Default parameters in the API

In the server portal, default settings can be provided for various settings centrally.
This way, they do not need to be passed to every API call.

* [[./Parameters/NetworkName|Network]]
* [[./Parameters/MaxStep|MaxStep]]
* [[./Parameters/MaxCost|MaxCost]]
* [[./Parameters/MaxResults|MaxResults]]
* [[./Parameters/IncludeAlternatives|IncludeAlternatives]]
* [[./Parameters/MaxAlternativeCost|MaxAlternativeCost]]
* [[./Parameters/MaxAlternativeCostRatio|MaxAlternativeCostRatio]]
* [[./Parameters/IncludeGeoms|IncludeGeoms]]
* [[./Parameters/MergeGeoms|MergeGeoms]]
* [[./Parameters/GeomsAsArea|GeomsAsArea]]
* [[./Parameters/PatternAsRegex|PatternAsRegex]]
* [[./Parameters/UseGeoJSonCoordinateSystem|UseGeoJSonCoordinateSystem]]
* [[./Parameters/EnrichAssetInformation|EnrichAssetInformation]]

The defaults for the alternative paths ([[./Parameters/IncludeAlternatives|IncludeAlternatives]], [[./Parameters/MaxAlternativeCost|MaxAlternativeCost]] and [[./Parameters/MaxAlternativeCostRatio|MaxAlternativeCostRatio]]) are only shown when your NetCon license unlocks the alternative paths. They only apply to a trace-out. A band in a request replaces both band defaults, and `IncludeAlternatives` false in a request switches the defaults off.

![[../Zimages/AppServer_NetConApi_Settings.png|AppServer_NetConApi_Settings.png]]

![[../Zimages/AppServer_NetConApi_DefaultSettings.png|AppServer_NetConApi_DefaultSettings.png]]