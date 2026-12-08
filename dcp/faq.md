---
layout: default
title: Frequently asked questions
nav_order: 13
parent: Build your own Data Commons
---

{:.no_toc}
# Data Commons Platform frequently asked questions

* TOC
{:toc}

## General questions

### Should I contribute my data to Google Data Commons or should I run my own instance?

If you have determined that your data is a [good fit for Data Commons](https://datacommons.org/faq#fit), the main considerations for whether to host your data in the Google Data Commons (datacommons.org) or in your own instance are as follows:
- If you have any private data, or you want to restrict access to your data, you must use your own instance.
- If you want to maintain governance and licensing over your data, you should use your own instance.
- If you want the widest possible visibility of your data, including direct access through Google Search, add your data to Google Data Commons.

For detailed comparison on the differences between Google Data Commons and a self-hosted instance, see the [Overview](about.md#comparison) page.

## Privacy and security

### Can I restrict access to my Data Commons instance?

Yes; there are many options for doing so. If you want an entirely private site with a non-public domain, you may consider using a Google Virtual Private Cloud to host your instance. If you want to have authentication and authorization controls on your site, there are also many other options. Please see [Restricting ingress for Cloud Run](https://cloud.google.com/run/docs/securing/ingress) for more information. 

Note that you cannot apply fine-grained access restrictions, such as access to specific data or pages. Access is either all or nothing. If you want to be able to partition off data, you would need to create additional custom instances.

### Will my data or queries end up in Google Data Commons? {#data-security}

Your user queries, observations data, or property values are never transferred to Google Data Commons. Your Data Commons instance does make API calls to the Google Data Commons instance (as depicted in [this diagram](/assets/images/dcp/dcp_prod.png)) in the following instances:
- At data load time, API calls are made from your instance to the Google instance to resolve entity names to [DCIDs](/glossary.html#dcid); for example, if your data refers to a particular country name, your instance will send an API request to look up its DCID. 
- At run time, for calls to the Resolve API, if you are using the default "target" setting, the Mixer server issues two requests for observations: a SQL query to your Spanner database and an API call to the Google Data Commons database. These requests only include DCIDs and contain no information about the original query or context of the user request. The data is joined by entity DCIDs.

## AI support

### Does the model use any Google technologies, such as Vertex AI?

Yes. The ingestion workflow uses Vertex AI to generate embeddings for your statistical variables and topics. The embeddings are stored in your Spanner database. In addition, when the Resolve API is triggered against variables and topics, at run time (by the Mixer). All calls to Vertex AI are made from your GCP project, not touching any other project or Google Data Commons. 

### Does the model use feedback from user behavior to adjust scoring?

No.

