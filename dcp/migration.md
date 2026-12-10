---
layout: default
title: Migrate from Custom Data Commons
nav_exclude: true
noindex: true
include_scripts: 
  - /assets/js/user-supplied-variables.js
  - /assets/js/syntax_highlighting.js
---

{:.no_toc}
# <span style="color: red;">Note: This page is a work in progress. Please do not use.</span>

{:.no_toc}
# Migrate from Custom Data Commons to Data Commons Platform

* TOC
{:toc}

## Overview of changes

The following section describes how the Data Commons Platform differs from Custom Data Commons.

### Infrastructure

* There is no local environment.
* All data and embeddings are stored in Cloud Spanner. 
* All data is stored in tables, with a graph view for nodes and edges, that is queryable with GQL.
* Data transformation from input files is performed by Cloud Dataflow and several custom components in a Cloud Batch job and Cloud Run Service, all orchestrated by Cloud Workflow. 
* The Mixer now defaults to "stale reads" (the previous version of data) when it first starts up, so there is no downtime during Mixer restarts. 
* You can configure input data files as separate imports. 
* You can rebuild data on a per-import basis, instead of rebuilding all data. 
* There is no NL Server.
* There is no web server or `website` repo.
* MCP functionality has been moved into the Mixer and the MCP server is removed. 

### Workflow

* A new `datacommons` command-line tool provides a single interface for performing various cloud actions.
* New Terraform scripts and modules are in a separate Github repository (datacommons/infra/dcp), with no need to clone the repo.
* You specify the data files you want to import when you run the ingestion workflow.
* Service restarts are automatically triggered when new data is sent (no need to manually restart the services container for data changes).

### Schema

* Observations can contain up to 3 entities/places. 
* Data sources and provenances are defined in MCF (not `config.json`).
* `config.json` is slightly modified.
* CSV column headings must be mapped to DCIDs (no built-in default names).

### APIs

* Basic [SDMX](https://sdmx.org/) read APIs are available: Availability and Data
* REST and Python V2 APIs support filtering and chaining on any property and arc direction, and resolution on any entity type.

### MCP

* New tools for getting metadata, searching child indicators, and resolving entities to DCIDs

## What's not changing

* CSV and MCF input file formats are still supported.
* Configuration is still provided in the `config.json` file.
