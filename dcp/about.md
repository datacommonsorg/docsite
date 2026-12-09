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

A Data Commons Platform instance natively joins your data and the Google Data Commons data (from datacommons.org) in a unified fashion. Your users can analyze the data seamlessly without the need for further data preparation.

You have full control over your own data and computing resources, with the ability to limit access to specific individuals or open it to the general public.

Your Data Commons instance is deployed on the Google Cloud Platform (GCP). 

## Why use a Data Commons Platform instance?

If you have the resources to develop and maintain a Data Commons instance, this is a good option for the following use cases:

- You want to host your data on your own website, and take advantage of Data Commons APIs and AI support.
- You want to overlay your data with Google Data Commons data but want to maintain ownership of the Cloud deployment and data.
- You want to overlay your private data with Google Data Commons data, and restrict access to it.

For the following use cases, you don't need your own Data Commons: 

- You want to share your data publicly on datacommons.org. In this case, please file a [data request](https://issuetracker.google.com/issues/new?component=1660823&template=2053232){: target="_blank"} in our issue tracker to get started.
- You want to make the Google public data or visualizations available in your own site. For this purpose, you can call the Data Commons APIs from your site; see [Data Commons web components](/api/web_components/index.html) for more details.

{: #comparison }
## Comparison between Google Data Commons and your own Data Commons

| Feature                                                      |  Google Data Commons | Your Data Commons instance |
|--------------------------------------------------------------|--------------------|---------------------|
| Natural language query interface                            | yes  |  yes, using any MCP client |
| Model Context Protocol (MCP) server | yes | yes |
| REST APIs                                                   |  yes | yes |
| Python and Pandas API wrappers                               |  yes  | yes |
| SDMX APIs        | yes |
| Interactive tools (Exploration tools, Statistical Variable Explorer, etc.) |  yes  |   no    |
| Access controls | n/a | yes, using any supported Cloud Run mechanisms<sup>1</sup> |
| Fine-grained data access controls<sup>2</sup> |  no | no | 

1. For example, Virtual Private Cloud, Cloud IAM, and so on. Please see [Isolate your instance's network traffic](production.md#isolate) for more information on these options. 
1. You cannot set access controls on specific data, only the entire custom site.

## System overview
{: #system-overview}

The Data Commons Platform runs entirely on Google Cloud Platform. It provides a "backend" data ingestion pipeline that transforms and loads your data into the Data Commons knowledge graph; and a "frontend" stack that serves queries for your data. Your instance is federated with the Google Data Commons so that, when a query is sent to your instance, the Data Commons service also sends calls to Google to join the data in the response.

Your instance uses data that you provide as raw CSV files in Cloud Storage. An ingestion pipeline converts the CSV data into the Data Commons format and stores the data in a Cloud Spanner database. 

The following diagram shows the architecture of Data Commons Platform.

![DCP architecture](/assets/images/dcp/dcp_prod.png)

The core Data Commons Platform consists of the following Google Cloud Platform services:

* [Cloud Storage](https://cloud.google.com/storage){: target="_blank"} – file storage system for storing your input data
* [Spanner](https://cloud.google.com/spanner){: target="_blank"} – database system for storing output data used for serving
* [Workflows](https://cloud.google.com/workflows){: target="_blank"} – workflow orchestration system that manages the data ingestion process from Cloud Storage and Cloud Spanner end to end
* [Dataflow](https://cloud.google.com/products/dataflow){: target="_blank"} – data processing pipeline that transforms the input data into output data
* [Cloud Run](https://cloud.google.com/run){: target="_blank"} – application hosting for the serving stack, additional data transformation logic and embeddings generation
* [Cloud Batch](https://cloud.google.com/batch){: target="_blank"} – additional data transformation logic

> **Note**: You have full control and ownership of your data. Your data is stored in a Cloud Storage bucket and a Spanner database, both of which you own and manage. Your data is never transferred to the Data Commons data stores managed by Google; see full details in this [FAQ](/dcp/faq.html#data-security). 

## Requirements and cost

You will need a [GCP](http://console.cloud.google.com) billing account and project.

> **Note:** Data Commons does not support local development.

In terms of development time and effort, to launch a site with your data in compatible format, you can expect it to take between 3 weeks and 4 months, depending on the personnel you have available.

The cost of running a Data Commons instance depends on the size of your data, the traffic you expect to receive, and the throughput you want. For a singly-homed service with 5 GB of data serving 1 M queries per month, you can expect a cost of approximately $400 per month. 

You can get precise information and cost estimation tools at [Google Cloud pricing](https://cloud.google.com/pricing){: target="_blank"}. The major cost drivers are Cloud Spanner and Cloud Run services. You will also need the following, but their cost is orders of magnitude less:
* Cloud Storage
* Cloud Run jobs
* Cloud Batch
* Cloud Dataflow

For a fully operational, robust production instance, you may also want:
* Cloud Networking
* Cloud Load balancing
* Cloud Memorystore for Redis
* Cloud Monitoring
See [Productionize your instance](production.md) for more details.

