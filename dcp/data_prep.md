---
layout: default
title: Prepare your input files
nav_exclude: true
noindex: true
include_scripts: /assets/js/syntax_highlighting.js
---

{:.no_toc}
# Prepare your input files

* TOC
{:toc}


The following procedures assume that you are familiar with defining nodes in MCF and structuring CSV file data. If not, please familiarize yourself with [Model your data](/dcp/data_model.html) before proceeding.

If you'd like to just start with some sample data, you can download the files from [https://github.com/datacommonsorg/datacommons/tree/main/samples/](https://github.com/datacommonsorg/datacommons/tree/main/samples/){: target="_blank"} and skip to [Import your data](/dcp/data_import.html).

## Step 1: Decide on a file and directory structure for your data

Data Commons Platform requires the following input:

* One or more MCF files that define your custom [provenances, sources](/data_model.html#sources), entities, and statistical variables
* One or more CSV files that provide the statistical observations
* One or more `config.json` file(s) that define "imports"; that is, the subset of data you want to import when you run the ingestion workflow.

Data Commons Platform allows for per-*provenance* file imports. A provenance corresponds to one or more tables, i.e. CSV files. Rather than batch-ingesting *all* your input data files at the same time, you can specify which files are to be imported in a given workflow. When you run the ingestion workflow, you provide the name of a directory containing the data files you want to import. The directory can contain files from one or more provenances. It can also contain nested subdirectories. 

> **Note:** The ingestion workflow operates on a per-import basis. When the workflow runs, it wipes all data associated with the specified import from Spanner. This means that each time you ingest new data for a given import, you must reingest all the data for that import. You cannot do "incremental"-type imports, involving only new rows.

When you organize your files into directories, keep in mind the following:

* A single "import" is identified by a directory and a `config.json` file. Each directory constituting a separate import must have its own `config.json` file. You can, however, ingest multiple imports during a single workflow run.
* Multiple CSV files can belong to the same provenance.
* A `config.json` file (representing one import) can contain multiple provenances; but one provenance must not be present in multiple `config.json` files.
* When you re-ingest an import, all the observations, timeseries and edges in the same provenance are destroyed and recreated. Therefore, once you have ingested an import, be sure to always include all the same files in the import for all future ingestions.

Let's look at a few illustrative examples representing possible import structures and patterns. The methods for configuring these structures are provided in [Step 5: Write your config.json file(s)](#config).

> **Note:** In the following examples, `ingestion_base` is the equivalent of `ingestion/input` or a custom directory you specified in the `ingestion_input_path` Terraform variable. You will store your files in at least one subdirectory of this path.

{:.no_toc}
### Example 1: Single import, single provenance

A single import with a single provenance can have all CSV files in the same directory, or split up into several subdirectories. All files are ingested together as a self-contained import. 

```
ingestion_base /
  |- my_first_import /    
    |– config.json  <--- Single import
    |– schema.mcf
    |- data1.csv
    |– my_data_2/     
      |– data2.csv
    |– my_data_3/
      |– data3.mcf
    |- archives/   <--- completely ignored
      |- 2025/
         |- config.json 
```

{:.no_toc}
### Example 2: Single import, multiple provenances

If you have data files from multiple provenances, it's a good idea to keep them in separate directories. Here's an example of a single import consisting of 2 provenances. In this case, all files are ingested as a single import during a workflow run.

```
ingestion_base/
  |- my_first_import /   
    |– config.json      <--- Single import
    |- shared_schema.mcf  <--- Optional
    |– my_provenance_1/ <--- First provenance
        |– data1.csv
        |- prov1_schema.mcf
    |– my_provenance_2/ <--- Second provenance
        |– data2.csv
        |- prov2_schema.mcf
```

{:.no_toc}
### Example 3: Multiple imports, one provenance per import

In this case, each import corresponds to a single provenance. When you run a workflow, you can select whether to import #1 or #2 or both.

```
ingestion_base /
  |– my_first_import/        
    |– config.json   <--- First import, first provenance
    |– schema1.mcf
    |– data1.csv
  |- my_second_import/        
    |– config.json   <--- Second import, second provenance
    |– schema2.mcf
    |– data2.csv
```

{:.no_toc}
### Example 4: Single schema-only import, multiple data imports {#example4}

In this example, the MCF file is shared across multiple imports.

```
ingestion_base /
  |– schema_import/        
    |– config.json   <--- Schema import, schema provenances
    |– schema.mcf
  |- import_1/        
    |– config.json   <--- First data import, first provenance
    |– data1.csv
  |- import_2/        
    |– config.json   <--- Second data import, second provenance
    |– data2.csv
```

## Step 2: Define provenances and sources in MCF

In Data Commons, a *source* is the provider of the data, usually an organization, represented by their web page URL. A *provenance* is the actual origin data, typically a database, a table in a database, or a CSV file. For public data, it is typically provided as a download from a specific web page.

All data files must be assigned to a provenance. Each provenance must reference a source. Many files may be assigned to the same provenance.

You may have several provenances and sources and you may want to use provenances or sources as an organizing principle for imports -- for example, one subdirectory per provenance.

### Identify or define a source

A provenance must be linked to a specific source. Your source may already exist in base Data Commons, if it is a large international organization (for example, the OECD). To look up existing sources:

1. Go to [https://datacommons.org/browser/Source](https://datacommons.org/browser/Source){: target="_blank"} and scroll to **Subject Type:Source**. If you find the source you need, note its DCID. If you don't find it here, continue to step 2.
2. In your browser bar, enter the following API query:

    <pre>
    https://api.datacommons.org/v2/node?key=<var>YOUR_API_KEY</var>&nodes=Source&property=%3C-typeOf</pre>
    If you don't find your source here, you will need to define one.

You define your source(s) in MCF. For example, let's define the source of hospital data described in the [data modeling page](/dcp/data_model.html) in [Entity types and entities schema](/dcp/data_model.html#entities).

```
Node: dcid:CalHCAI
typeOf: dcs:Source
name: "California Department of Health Care Access and Information"
url: "https://hcai.ca.gov/"
description: "The California Department of Health Care Access and Information is part of the California Health and Human Services Agency."
```

The following fields are required:

* `Node`: The DCID of the source you are defining.
* `typeOf`: This must be `dcs:Source`.
* `name`: A human-readable name.
* `url`: The organization's landing page.

You may also include the following optional fields:

* `description`: An extended, more detailed description of the source.
* `domain`: The source's internet domain name.

When you link to this source in a provenance definition, you use its DCID, in this case `dcid:CalHCAI`.

### Define a provenance

You declare provenances for your data files in an MCF file. Let's define a provenance for the adolescent smoking dataset from the World Health Organization (WHO), described in the [data modeling page](/dcp/data_model.html) in [Statistical variables](/dcp/data_model.html#vars). In this case, the WHO is already defined as a source in Data Commons, so we don't need to redefine it.

```
Node: dcid:WHOPrevalenceOfAdolescentSmoking
typeOf: dcs:Provenance
source: dcid:dc/s/WorldHealthOrganizationWho
name: "Prevalence of current cigarette smoking among adolescents"
description: "Annual global percentage of school-going adolescents of a specified age range who report smoking cigarettes either daily or occasionally, usually with reference to the 30 days prior to the survey. Data is collected via the Global School-based Student Health Survey, the Global Youth Tobacco Survey and other national surveys."
url: "https://platform.who.int/data/maternal-newborn-child-adolescent-ageing/indicator-explorer-new/MCA/prevalence-of-current-cigarette-smoking-among-adolescents"
sourceDataUrl: "https://platform.who.int/data/maternal-newborn-child-adolescent-ageing/indicator-explorer-new/MCA/prevalence-of-current-cigarette-smoking-among-adolescents"
```

And here's an example for the California hospitals data described in the [data modeling page](/dcp/data_model.html) in [Entity types and entities schema](/dcp/data_model.html#entities).

```
Node: dcid:CalHCAIHospitalUtilization
typeOf: dcs:Provenance
source: dcid:CalHCAI
name: "Hospital Annual Utilization Report"
description: "Annual utilization data reported by hospitals contains basic licensing information including bed classifications; patient demographics including occupancy rates, the number of discharges and patient days by bed classification, and the number of live births; as well as information on the type of services provided including the number of surgical operating rooms, number of surgeries performed (both inpatient and outpatient), the number of cardiovascular procedures performed, and licensed emergency medical services provided."
url: "https://data.chhs.ca.gov/dataset/hospital-annual-utilization-report"
sourceDataUrl: "https://data.chhs.ca.gov/dataset/1902083c-f16a-434d-b8ac-f7a573a305df/resource/355051b2-a10c-4429-9da6-69edc65b7834/download/hosp25_util_data_final.xlsx"
license: "https://data.chhs.ca.gov/pages/terms"
citation: "Department of Health Care Access and Information (HCAI), Hospital Annual Utilization Report"
```

The following fields are required (some metadata fields are omitted from the examples above for brevity):

* `Node`: The DCID of the provenance you are defining.
* `typeOf`: This must be `dcs:Provenance`.
* `name`: A human-readable name. For example: `"Current Population Survey (CPS) Monthly Labor Force Statistics"`.
* `description`: A 1–2 sentence description of the table and metrics covered, the table ID and edition, the coverage (e.g. specific country or global) and granularity (e.g. national, state, county, census tract). For example: `"Monthly and annual Consumer Price Index (CPI) datasets across U.S. national, regional, and metropolitan area levels, produced by the U.S. Bureau of Labor Statistics (BLS)."`
* `source`: The provider of the data, using its DCID. This may be a source that already exists in base Data Commons, like the WHO in the first example above. If there is no suitable existing source, you need to define one, as described above and then refer to it here.
* `url`: The public landing page that embeds the data or refers to a downloadable artifact. It must include the prefix, i.e. http(s). For example: `"https://www.bls.gov/cpi/"`.
* `sourceDataUrl`: The URL of a direct download or API call. It must include the prefix, i.e. http(s). For example: `"https://download.bls.gov/pub/time.series/cu/cu.data.1.AllItems"`.
* `citation`: The publisher citation (organization, edition, table title/ID and URL). For example: `"U.S. Bureau of Labor Statistics, Consumer Price Index, https://www.bls.gov/cpi/"`.
* `license`: The URL of the web page that provides the license or terms of use of the data. For example: `"https://www.bls.gov/bls/linksite.htm"`.
* `licenseType`: The DCID of the value of the Data Commons [`LicenseTypeEnum`](https://datacommons.org/browser/LicenseTypeEnum){: target="_blank"} for the license. For example: `dcs:PublicDomain`.

You can also include the following optional metadata:

* `descriptionUrl`: Metadata, codebook, or methodology page that describes the data. Recommended.
* `earliestObservationDate` and/or `latestObservationDate`: This should be in ISO format, i.e. *YYYY*, *YYYY*-*MM*, or *YYYY*-*MM*-*DD*.

## Step 3: Define nodes in MCF

See [Model your data](/dcp/data_model.html) for details.

## Step 4: Prepare CSV files

See [Model your data](/dcp/data_model.html) for details.

Your files can have any column headings you want; you will map them to DCIDs, as described in [Step 5: Write your config.json file(s)](#config). Columns can be in any order.

## Step 5: Write your config.json file(s) {#config}

Each `config.json` file (in separate directories) defines a self-contained "import" so that you can control which files to ingest at a given time.

A `config.json` file specifies the following:

* The files to be included in the import.
* The sources and provenances of the data in the CSV files.
* Column mappings between the CSV column headings and DCIDs.

Here is the general structure of the file:

<pre>
{
  "inputFiles": [
    {
      "pattern": "<var>FILE_MATCHING_EXPRESSION</var>",
      "importType": "observations" | "entities",
      "provenance": "<var>PROVENANCE_DCID</var>",
      "columnMappings": {
        # The following mappings apply to an observations import:
         "dcid:variableMeasured": "<var>COLUMN_HEADING</var>",
         "dcid:observationDate": "<var>COLUMN_HEADING</var>",
         "dcid:value": "<var>COLUMN_HEADING</var>",
         "dcid:<var>ENTITY</var>": "<var>COLUMN_HEADING</var>", 
         ...,
        # The following mappings apply to an entities import:
         "dcid:dcid": "<var>COLUMN_HEADING</var>",
         "dcid:typeOf": "<var>COLUMN_HEADING</var>",
         "dcid:<var>PROPERTY</var>": "<var>COLUMN_HEADING3</var>",
         "dcid:<var>PROPERTY</var>": "<var>COLUMN_HEADING4</var>",
         ...,
      },
      "ignoreColumns": [ "<var>COLUMN_HEADING1</var>", "<var>COLUMN_HEADING2</var>" ], # Required if there are additional columns in the CSV files. 
    }, 
    {...},
    {...} 
  ]
}
</pre>

The fields are as follows:

* `pattern` (required): A single file name or a wildcard expression that identifies matching files in the current directory and/or subdirectory. Expressions use glob syntax. Here are some examples:
    * `*` or `./*` matches all files in the current directory only.
    * `**/*` or `./**/*` matches all files in the current directory and all subdirectories.
    * `my_sub/*` matches all files in the `my_sub` directory only.
    * `{schema.mcf,csv/*}` matches a file named `schema.mcf` and all files under directory `csv`.

    A pattern can match CSV files, MCF files, or both. Together, your input file entries must match all CSV and MCF files you want to ingest in the import.

* `provenance`: Required for all input files. It specifies the provenance DCID that applies to all the observations or entities contained in the matched files.

* `importType`: Specifies whether the CSV files matching the pattern contain observations or entities. (The default is `observations`.)

* `columnMappings`: Required for CSV files. It maps heading columns in the matched CSV files to DCIDs. (It is not needed for MCF files.) 
   * For observations imports, the first 3 mappings are always required, regardless of the number of entities. At least one entity mapping must be present. Additional entity mappings are required for each custom observation property present in your CSVs. The _ENTITY_ is `dcid:observationAbout` or <code>dcid:<var>CUSTOM_OBSERVATION_PROPERTY_NAME</var></code> you have defined in MCF.
   * For entities imports, the first 2 mappings are always required, and mappings are required for all remaining columns. (If there is no existing property to which to map your heading, you will need to [create one](/dcp/data_model.html#props).)
   
* `ignoreColumns`: Required if any of the CSV files have additional columns that are not listed in the column mappings. Not needed otherwise.

### Examples

In the following examples, all files constitute a single import.

{:.no_toc}
#### Example 1: 1 MCF file, 1 CSV file, 1 provenance, single directory {#ex1}

The following example uses the smokers sample from the [data modeling page](/dcp/data_model.html#vars). There is a single MCF file that defines all nodes (variables, provenances) for all observations. Let's say the files are organized into the same directory, as follows:


```
ingestion_base /
  |- my_import_directory /    
    |– config.json 
    |– schema.mcf
    |- smokers.csv
```

The `config.json` file would be as follows:

```json
{
  "inputFiles": [
     {
      "pattern": "*",
      "provenance": "dcid:WHOPrevalenceOfAdolescentSmoking",
      "columnMappings": {
        "dcid:variableMeasured": "variable",
        "dcid:observationAbout": "country",
        "dcid:observationDate": "year",
        "dcid:value": "value"
      }
    }
  ]
}
```

{:.no_toc}
#### Example 2: Column mappings for multi-entity observations

Using the example diplomatic relationships dataset described in the [data modeling page](/dcp/data_model.html#multi) involving a multi-entity variable, the column mappings would look like this:

```
...
 "columnMappings": {
    "dcid:variableMeasured": "Variable",
    "dcid:sendingCountry": "SendingCountry",
    "dcid:destinationCountry": "DestinationCountry",
    "dcid:observationDate": "Year",
    "dcid:value": "Value"
  }
...
```

{:.no_toc}
#### Example 3: 2 specific MCF files, 2 CSV files, 2 provenances, 2 subdirectories {#ex3}

This example reuses the OECD sample in the [Data Commons GitHub repo](https://github.com/datacommonsorg/datacommons/tree/main/samples/OECD_wage_data){: target="_blank"}, but separates the 
2 provenances into subdirectories, which is a common (and recommended) design pattern.

```
my_import_directory /    
|– config.json 
|- annual_average_wages/
   |- annual_average_wages.mcf
   |- annual_average_wages.csv
|- gender_wage_gap/
   |- gender_wage_gap.mcf
   |– gender_wage_gap.csv 
```

The `config.json` file would look like this:

```json
{
  "inputFiles": [
    {
      "pattern": "annual_average_wages/*",
      "provenance": "dcid:OECDWages",
      "columnMappings": {
        "dcid:variableMeasured": "variable",
        "dcid:observationAbout": "country",
        "dcid:observationDate": "year",
        "dcid:value": "value"
      }
    },
    {
      "pattern": "gender_wage_gap/*",
      "provenance": "dcid:OECDGenderWageGap",
      "columnMappings": {
        "dcid:variableMeasured": "variable",
        "dcid:observationAbout": "country",
        "dcid:observationDate": "year",
        "dcid:value": "value"
      }
    }
  ]
}
```

{:.no_toc}
#### Example 4: 1 shared MCF file, 2 specific MCF files, 2 CSV files, 2 provenances, 2 subdirectories {#ex4}

This is the same example as above, but let's imagine that we had to create a new source for the OECD. Instead of redefining the source for every provenance, we can create a top-level file that defines it once.

```
my_import_directory /    
|– config.json
|- shared.mcf
|- annual_average_wages/
   |- annual_average_wages.mcf
   |- annual_average_wages.csv
|- gender_wage_gap/
   |- gender_wage_gap.mcf
   |– gender_wage_gap.csv 
```

The `config.json` file would look like this:

```json
{
  "inputFiles": [
    { "pattern": "shared.mcf" },
    {
      "pattern": "annual_average_wages/*",
      "provenance": "dcid:OECDWages",
      "columnMappings": {
        "dcid:variableMeasured": "variable",
        "dcid:observationAbout": "country",
        "dcid:observationDate": "year",
        "dcid:value": "value"
      }
    },
    {
      "pattern": "gender_wage_gap/*",
      "provenance": "dcid:OECDGenderWageGap",
      "columnMappings": {
        "dcid:variableMeasured": "variable",
        "dcid:observationAbout": "country",
        "dcid:observationDate": "year",
        "dcid:value": "value"
      }
    }
  ]
}
```

{:.no_toc}
#### Example 5: 1 MCF file, 1 observation CSV file + 1 entity CSV file, 1 provenance, single directory {#ex5}

If you're importing both entity and observation CSV files, each needs its own input file declaration. This example uses the hospitals data sample from the [data modeling page](/dcp/data_model.html#entities). There is a single MCF file that defines all nodes (source, provenance, entity types, enums, and variables) for both entities and observations. Let's say the files are organized into the same directory, as follows:

```
ingestion_base /
  |- my_import_directory /    
    |– config.json 
    |– schema.mcf
    |- hospital_entities.csv
    |- hospital_observations.csv
```

The `config.json` file would look like this:

```json
{
  "inputFiles": [
    {
      "pattern": "{schema.mcf,hospital_entities.csv}",
      "provenance": "dcid:CalHCAIHospitalUtilization",
      "importType": "entities",
      "columnMappings": {
         "dcid:typeOf": "type",
         "dcid:dcid": "hospitalId",
         "dcid:name": "hospitalName",
         "dcid:address": "hospitalAddress",
         "dcid:City": "city",
         "dcid:postalCode": "zip",
         "dcid:County": "county",
         "dcid:hospitalCategory": "License_type"
    }
  },
    {
      "pattern": "{schema.mcf,hospital_observations.csv}",
      "provenance": "dcid:CalHCAIHospitalUtilization",
      "columnMappings": {
         "dcid:observationAbout": "hospital_id",
         "dcid:observationDate": "year",
         "dcid:variableMeasured": "variable",
         "dcid:value": "value",
         "dcid:unit": "unit",
         "dcid:observationPeriod": "observationPeriod"
      }
    }
  ]
}
```
