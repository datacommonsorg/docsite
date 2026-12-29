---
layout: default
title: Query your data with SDMX
nav_exclude: true
noindex: true
include_scripts: /assets/js/syntax_highlighting.js
---

{:.no_toc}
# Query data using SDMX

* TOC
{:toc}

In addition to the [REST](https://docs.datacommons.org/api/rest/v2/) and [Python](https://docs.datacommons.org/api/python/v2/) APIs, Data Commons Platform supports a limited version of the [SDMX](https://sdmx.org/){: target="_blank"} (Statistical Data and Metadata eXchange) [version 3.0](https://sdmx.org/wp-content/uploads/SDMx_3-0-0_Major_Changes_FINAL-1_0.pdf){: target="_blank"} standard API GET requests. For Milestone 1, the equivalent of the REST Observation API is supported: you can query to discover what data is available for given entities, and to fetch time series data (observations), both single-entity and multi-entity. 

> **Note:** Currently, *only* the SDMX API can be used to query multi-entity observations. You can continue to use REST and Python for single-entity observations.

## Endpoints 

The base URL for SDMX endpoints is:

<pre>
<var>YOUR_APPLICATION_URL</var>/core/api/sdmx/v3/
</pre>

The currently supported endpoints are:

|    **API**         |    **URI path**   |    **Description**     |
|:------------------ |:----------------- |:---------------------- |
|  [Availability](https://github.com/sdmx-twg/sdmx-rest/blob/v2.0.0/doc/availability.md){: target="_blank"}  |  [/availability](#availability)  |  Gets metadata about the data  available for selected entities and variables |
|  [Data](https://github.com/sdmx-twg/sdmx-rest/blob/v2.0.0/doc/data.md){: target="_blank"}  |  [/data](#data) |  Fetches statistical observations for selected entities and variables   |


### Common parameters

All endpoints use the following parameters after the endpoint, that represent the standard SDMX parameters `context`, `agencyID`, `resourceID`, `version` and `key`, respectively:

```
dataflow/DC/DF_OBS/1.0.0/*
```

The key always uses the wildcard `*`.

## Availability

The Availability API allows you to find out what data and metadata is available for a given variable, without getting the observations. You can get a list of provenances, entities (places), and other metadata, if available.

For details on request syntax, query parameters, response format, and single-entity variable query examples, please see <https://docs.datacommons.org/api/sdmx/availability.html>. Multi-entity variable queries are provided below.

### Multi-entity variable examples

The following examples use the diplomatic representation dataset described in [Multi-entity variables](/dcp/data_model.html#multi).

{:.no_toc}
#### Example 1: Get all the entities that have data for a corresponding entity

This example gets all the destination countries that have data for one sending country, France.

Request:
{: .example-box-title}

<pre>
curl -g "https://<var>APPLICATION_URL</var>/core/api/sdmx/v3/availability/dataflow/DC/DF_OBS/1.0.0/*/destinationCountry?c[variableMeasured]=Index_DiplomaticRepresentation_Embassy&c[sendingCountry]=country/FRA"
</pre>
{: .example-box-content .scroll}

Response:
{: .example-box-title}

```json
{
  "meta": {
    "schema": "https://json.sdmx.org/2.0.0/sdmx-json-structure-schema.json",
    "id": "DF_OBS_AVAILABILITY",
    "prepared": "2026-12-29T02:27:46Z",
    "sender": {
      "id": "DC"
    }
  },
  "data": {
    "dataConstraints": [
      {
        "id": "DF_OBS_AVAILABILITY",
        "agencyID": "DC",
        "version": "1.0.0",
        "name": "Available DF_OBS data",
        "role": "Actual",
        "cubeRegions": [
          {
            "include": true,
            "keyValues": [
              {
                "id": "destinationCountry",
                "include": true,
                "values": [
                  {
                    "value": "country/AFG"
                  },
                  {
                    "value": "country/AUS"
                  },
                  {
                    "value": "country/BFA"
                  },
                  {
                    "value": "country/BLR"
                  },
                  {
                    "value": "country/CAN"
                  },
                  {
                    "value": "country/FJI"
                  },
                  {
                    "value": "country/GEO"
                  },
                  {
                    "value": "country/MLI"
                  },
                  {
                    "value": "country/MMR"
                  },
                  {
                    "value": "country/SWE"
                  },
                  {
                    "value": "country/TCD"
                  }
                ]
              }
            ]
          }
        ]
      }
    ]
  }
}
```
{: .example-box-content .scroll}

{:.no_toc}
#### Example 2: Get the entities that have data for a specific property, filtered by entity (place) type and parent

This example gets all the sending countries in Europe that have data.

Request:
{: .example-box-title}

<pre>
https://<var>APPLICATION_URL</var>/core/api/sdmx/v3/availability/dataflow/DC/DF_OBS/1.0.0/*/country?c[variableMeasured]=Index_DiplomaticRepresentation_Embassy&c[sendingCountry.containedInPlace+]=europe&c[sendingCountry.typeOf]=Country
</pre>
{: .example-box-content .scroll}

Response:
{: .example-box-title}

```json
{
  "meta": {
    "schema": "https://json.sdmx.org/2.0.0/sdmx-json-structure-schema.json",
    "id": "DF_OBS_AVAILABILITY",
    "prepared": "2026-12-29T02:32:10Z",
    "sender": {
      "id": "DC"
    }
  },
  "data": {
    "dataConstraints": [
      {
        "id": "DF_OBS_AVAILABILITY",
        "agencyID": "DC",
        "version": "1.0.0",
        "name": "Available DF_OBS data",
        "role": "Actual",
        "cubeRegions": [
          {
            "include": true,
            "keyValues": [
              {
                "id": "sendingCountry",
                "include": true,
                "values": [
                  {
                    "value": "country/ALB"
                  },
                  {
                    "value": "country/AND"
                  },
                  {
                    "value": "country/ARM"
                  },
                  {
                    "value": "country/AUT"
                  },
                  {
                    "value": "country/AZE"
                  },
                  {
                    "value": "country/BEL"
                  },
                  {
                    "value": "country/BGR"
                  },
                  {
                    "value": "country/BIH"
                  },
                  {
                    "value": "country/BLR"
                  },
                  {
                    "value": "country/CHE"
                  },
                  {
                    "value": "country/CYP"
                  },
                  {
                    "value": "country/CZE"
                  },
                  {
                    "value": "country/DEU"
                  },
                  {
                    "value": "country/DNK"
                  },
                  {
                    "value": "country/ESP"
                  },
                  {
                    "value": "country/EST"
                  },
                  {
                    "value": "country/FIN"
                  },
                  {
                    "value": "country/FRA"
                  },
                  {
                    "value": "country/GBR"
                  },
                  {
                    "value": "country/GEO"
                  },
                  {
                    "value": "country/GRC"
                  },
                  {
                    "value": "country/HRV"
                  },
                  {
                    "value": "country/HUN"
                  },
                  {
                    "value": "country/IRL"
                  },
                  {
                    "value": "country/ISL"
                  },
                  {
                    "value": "country/ITA"
                  },
                  {
                    "value": "country/KAZ"
                  },
                  {
                    "value": "country/LTU"
                  },
                  {
                    "value": "country/LUX"
                  },
                  {
                    "value": "country/LVA"
                  },
                  {
                    "value": "country/MDA"
                  },
                  {
                    "value": "country/MKD"
                  },
                  {
                    "value": "country/MLT"
                  },
                  {
                    "value": "country/MNE"
                  },
                  {
                    "value": "country/NLD"
                  },
                  {
                    "value": "country/NOR"
                  },
                  {
                    "value": "country/POL"
                  },
                  {
                    "value": "country/PRT"
                  },
                  {
                    "value": "country/ROU"
                  },
                  {
                    "value": "country/RUS"
                  },
                  {
                    "value": "country/SMR"
                  },
                  {
                    "value": "country/SRB"
                  },
                  {
                    "value": "country/SVK"
                  },
                  {
                    "value": "country/SVN"
                  },
                  {
                    "value": "country/SWE"
                  },
                  {
                    "value": "country/TUR"
                  },
                  {
                    "value": "country/UKR"
                  },
                  {
                    "value": "country/VAT"
                  },
                  {
                    "value": "country/XKS"
                  }
                ]
              }
            ]
          }
        ]
      }
    ]
  }
}
```
{: .example-box-content .scroll}


## Data

The Data API returns actual observations for specific variables, filtered by various criteria. 

For details on request syntax, query parameters, response format, and single-entity variable query examples, please see <https://docs.datacommons.org/api/sdmx/data.html>. Multi-entity variable queries are provided below.

### Multi-entity variable query examples

The following examples use the diplomatic representation dataset described in [Multi-entity variables](/dcp/data_model.html#multi).

{:.no_toc}
#### Example 1: Get all the observations for 1 property (sending country) 

This example gets all observations for Albania as a sending country.

Request:
{: .example-box-title}

<pre>
curl -g "https://<var>APPLICATION_URL</var>/core/api/sdmx/v3/data/dataflow/DC/DF_OBS/1.0.0/*?c[variableMeasured]=Index_DiplomaticRepresentation_Embassy&c[sendingCountry]=country/ALB"
</pre>
{: .example-box-content .scroll}

Response:
{: .example-box-title}

```csv
STRUCTURE,STRUCTURE_ID,ACTION,variableMeasured,destinationCountry,sendingCountry,unit,measurementMethod,observationPeriod,provenance,TIME_PERIOD,OBS_VALUE,scalingFactor,facetId
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/ARE,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/AUS,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2025,0.75,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/AUS,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2024,0.75,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/AUS,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,0.75,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/AUT,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,0.75,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/BEL,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/BGR,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/BRA,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/CAN,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/CHE,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/CHN,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/CZE,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/DEU,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/DNK,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/EGY,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/ESP,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/FRA,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/GBR,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/GRC,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/HRV,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/HUN,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,0.75,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/ISR,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/ITA,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/JPN,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/KWT,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/MKD,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/MNE,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/NLD,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/POL,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/QAT,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/ROU,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/RUS,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/SAU,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/SRB,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/SVK,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/SVN,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/SWE,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2025,0.75,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/SWE,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/TUR,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/USA,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/VAT,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/XKS,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
```
{: .example-box-content .scroll}

{:.no_toc}
#### Example 2: Get all the observations for 2 properties (sending country and destination country)

This example gets all observations about about Albania as a sending country and Canada as a destination country.

Request:
{: .example-box-title}

<pre>
curl -g "https://<var>APPLICATION_URL</var>/core/api/sdmx/v3/data/dataflow/DC/DF_OBS/1.0.0/*?c[variableMeasured]=Index_DiplomaticRepresentation_Embassy&c[sendingCountry]=country/ALB&c[destinationCountry]=country/CAN"
</pre>
{: .example-box-content .scroll}

Response:
{: .example-box-title}

```csv
STRUCTURE,STRUCTURE_ID,ACTION,variableMeasured,destinationCountry,sendingCountry,unit,measurementMethod,observationPeriod,provenance,TIME_PERIOD,OBS_VALUE,scalingFactor,facetId
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/CAN,country/ALB,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
```
{: .example-box-content .scroll}

{:.no_toc}
#### Example 3: Get all the observations for one specific property (sending country) and all entities (places), filtered by entity (place) type and parent

This example gets all observations about the relationship between one sending country, Canada, and all the destination countries in Europe.

Request:
{: .example-box-title}

<pre>
curl -g "https://<var>APPLICATION_URL</var>/core/api/sdmx/v3/data/dataflow/DC/DF_OBS/1.0.0/*?c[variableMeasured]=Index_DiplomaticRepresentation_Embassy&c[sendingCountry]=country/CAN&c[destinationCountry.containedInPlace+]=europe&c[destinationCountry.typeOf]=Country"
</pre>
{: .example-box-content .scroll}

Response:
{: .example-box-title}

```csv
STRUCTURE,STRUCTURE_ID,ACTION,variableMeasured,destinationCountry,sendingCountry,unit,measurementMethod,observationPeriod,provenance,TIME_PERIOD,OBS_VALUE,scalingFactor,facetId
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/LTU,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2024,0.75,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/LTU,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/LVA,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/SVK,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/BEL,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/DNK,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/HRV,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/GBR,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/HUN,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/UKR,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/NOR,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/RUS,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/SWE,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/CZE,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/SRB,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/PRT,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/NLD,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/ROU,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/VAT,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/POL,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/FIN,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/KAZ,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/ITA,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/FRA,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/GRC,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/ISL,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/TUR,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/DEU,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/CHE,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/AUT,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/ESP,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
dataflow,DC:DF_OBS(1.0.0),I,Index_DiplomaticRepresentation_Embassy,country/IRL,country/CAN,NotApplicable,NotApplicable,NotApplicable,DiplomaticsDiplomaticRepresentation,2023,1,,17703211814267338422
```
{: .example-box-content .scroll}