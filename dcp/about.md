---
layout: default
title: Build your own Data Commons
nav_exclude: true
noindex: true
---

* TOC
{:toc}

{:.no_toc}
# About Data Commons Platform

## Overview

A Data Commons Platform instance natively joins your data and the Google Data Commons data (from datacommons.org) in a unified fashion. Your users can visualize and analyze the data seamlessly without the need for further data preparation.

You have full control over your own data and computing resources, with the ability to limit access to specific individuals or open it to the general public.

Note that each new Data Commons is deployed using the Google Cloud Platform (GCP). 

## Why use a Data Commons Platform instance?

If you have the resources to develop and maintain a Data Commons instance, this is a good option for the following use cases:

- You want to host your data on your own website, and take advantage of Data Commons APIs and AI support.
- You want to add your own data to Google Data Commons but want to maintain ownership of the Cloud data.
- You want to add your own private data to Data Commons, and restrict access to it.

For the following use cases, you don't need your own Data Commons: 

- You want to share your data publicly on datacommons.org. In this case, please file a [data request](https://issuetracker.google.com/issues/new?component=1660823&template=2053232){: target="_blank"} in our issue tracker to get started.
- You want to make the Google public data or visualizations available in your own site. For this purpose, you can call the Data Commons APIs from your site; see [Data Commons web components](/api/web_components/index.html) for more details.

{: #comparison }
## Comparison between Google Data Commons and your own Data Commons

| Feature                                                      |  Google Data Commons | Your Data Commons instance |
|--------------------------------------------------------------|--------------------|---------------------|
| Interactive tools (Exploration tools, Statistical Variable Explorer, etc.) |  yes  |   no    |
| Natural language query interface                            | yes, using Google AI technologies and models  |  yes, using open-source models<sup>1</sup>  and Google Vertex AI |
| Model Context Protocol (MCP) server | yes | yes |
| REST APIs                                                   |  yes | yes |
| Python and Pandas API wrappers                               |  yes  | yes |
| Site access controls | n/a | yes, using any supported Cloud Run mechanisms<sup>3</sup> |
| Fine-grained data access controls<sup>4</sup> |  no | no | 

1. Open-source Python ML library, Sentence Transformers model, from [https://huggingface.co/sentence-transformers](https://huggingface.co/sentence-transformers){: target="_blank"}.
1. For example, Virtual Private Cloud, Cloud IAM, and so on. Please see [Isolate your instance's network traffic](production.md#isolate) for more information on these options. 
1. You cannot set access controls on specific data, only the entire custom site.

## System overview
{: #system-overview}

Essentially, your Data Commons instance is a mirror of the Google Data Commons, that runs in [Docker](http://docker.com) containers hosted in Google Cloud Platform. When a query is sent to your instance, the Data Commons server fetches both Google and your data. 

Your instance uses data that you provide as raw CSV files. An ingestion pipeline converts the CSV data into the Data Commons format and stores this in a Cloud database. 

The following diagram shows the architecture of Data Commons Platform.

![DCP architecture](/assets/images/dcp/dcp_prod.png)

Data Commons Platform consists of the following Google Cloud Platform services:

* [Cloud Storage](https://cloud.google.com/storage){: target="_blank"} – file storage system for storing your input data
* [Spanner](https://cloud.google.com/spanner){: target="_blank"} – database system for storing output data used for serving
* [Workflows](https://cloud.google.com/workflows){: target="_blank"} – workflow orchestration system that manages the data ingestion process from Cloud Storage and Cloud Spanner end to end
* [Dataflow](https://cloud.google.com/products/dataflow){: target="_blank"} – data processing pipeline that transforms the input data into output data
* [Cloud Run](https://cloud.google.com/run){: target="_blank"} – application hosting for additional Data Commons transformation logic and web serving components
* [Cloud Batch](https://cloud.google.com/batch){: target="_blank"} – execution of ingestion preprocessing logic 
* (Optional) [Memorystore for Redis](https://docs.cloud.google.com/memorystore/docs/redis){: target="_blank"} – data caching engine to boost query performance

> **Note**: You have full control and ownership of your data, which will live in Cloud Storage and Spanner data stores that you own and manage. Your data is never transferred to the Data Commons data stores managed by Google; see full details in this [FAQ](/dcp/faq.html#data-security). 

In addition to the data, Data Commons Platform consists of several Docker container images: 
- 3 containers for ingesting and loading your data and embeddings used for natural-language processing
- A "services" container, with the core services that serve the data

## Requirements and cost

Data Commons Platform runs on Google Cloud Platform (GCP), using Google Cloud Run, a serverless solution that provides auto-scaling and other benefits. You will need the following:

- A [GCP](http://console.cloud.google.com) billing account and project

> **Note:** Data Commons does not support local development.

In terms of development time and effort, to launch a site with custom data in compatible format and no UI customization, you can expect it to take less than three weeks. If you need substantial UI customization it may take up to four months.

The cost of running a site on Google Cloud Platform depends on the size of your data, the traffic you expect to receive, and the amount of geographical replication you want. For a singly-homed service with 5 GB of data serving 1 M queries per month, you can expect a cost of approximately $400 per month. 

You can get precise information and cost estimation tools at [Google Cloud pricing](https://cloud.google.com/pricing){: target="_blank"}. A GCP setup must include:
- Cloud Spanner
- Cloud Storage
- Cloud Run jobs and services
- Cloud Batch
- Cloud Dataflow
- Cloud Workflows

You may also need Cloud Networking, Cloud Load balancing, and Redis Memorystore (see [Productionize your instance](production.md) for details).

