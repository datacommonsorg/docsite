---
layout: default
title: Model your data
nav_exclude: true
noindex: true
include_scripts: /assets/js/syntax_highlighting.js
---

{:.no_toc}
# Model your data

* TOC
{:toc}

This page discusses how to model your data according to the Data Commons schema – independent of data or file formats or other practical tasks. Before proceeding, you should familiarize yourself with the basics of the Data Commons data model by reading through [Key concepts](/data_model.html), in particular, entities, statistical variables, and observations.

You provide your data in the form of observations. You will likely need to define variables, or metrics. You may also need to define additional classes or entities (instances of classes) or properties. We'll describe each in turn, along with guidelines to ensure consistency and linkability across different datasets.

## Overview of the Data Commons schema

Observations – numerical data – form the core of Data Commons data. You typically provide observations in a tabular format, using CSV files. However, those CSV files must use a particular schema. Below is the Data Commons schema format along with a few examples.


|  _OBSERVATION_ENTITY_ |  _OBSERVATION_VARIABLE_ | _OBSERVATION_DATE_ | _OBSERVATION_VALUE_ | _OBSERVATION_UNIT_ | [_MEASUREMENT_METHOD_] | [_OBSERVATION_PERIOD_] |
|------------|--------------|--------------|-------------|--------------|------------|-----|
| country/BEL | Annual_Average_Wage | 2000 | 54577.62735 |  USD | |  | 
| country/NOR | Annual_Average_Wage | 2016 | 55473.13671 | USD |  |  |
| country/DNK | Difference_Median_Wages_To_Male_Median_Wages | 2017 | 5.296691966   | percent | | |
| country/AUS | Difference_Median_Wages_To_Male_Median_Wages | 2019 | 15.31165312 | percent |  | | 
| nces/020024000035 | Percent_Student_AsAFractionOf_Count_Teacher | 2025 | 7.27 | percent | US_NCES_Demographics  | P1Y |
|  nces/063417010049  |  Count_Faculty_FullTimeEmployee_Nurse |  2024 | 1 |  |  | | 


The _OBSERVATION_ENTITY_ is the level to which your data is aggregated. Most commonly it is a place or geographical location, such as a country, city, or other administrative area. But it could also be a non-geographical entity, such as an organization, a school, a hospital, a bank, or any other entity for which you are reporting aggregated measurements. Each row reports one observation aggregated to that level. For most geographical entities, they already exist in Google Data Commons so you don't need to define them. For other non-geographical entities, you may need to define them before you can report observations for them. Note that the observation entity is very rarely the population being measured; it is, rather, the _scope_ at which the population is being measured.

These examples only involve a single entity. But there may be up to 3 separate entities that make up a single observation; for example, a source country and destination country; a lender and borrower, a donor and recipient, and so on. These are known as _observation properties_ and are discussed in [Multi-entity variables and observations](#multi).

_VARIABLE_MEASURED_ is the name of a specific metric being reported. The variable consists of a measure (e.g. "median age") on a set of things of a certain type (e.g. "persons") that may satisfy some set of constraints (e.g. "gender is female"). (More about this below.) The variable may be one that already exists in Google Data Commons, or it can be one that you define (see [Statistical variables schema](#vars)).

The _OBSERVATION_UNIT_ is the unit of measurement for the observation, such as USD, percent etc.

The last two are additional optional fields that provide more information about the data collection and methodology. These fields are described in [Observations schema](#obs).

Note that, if you want your observations to be linked to other observations or entities in the graph, the cell contents of all these fields (except for the year and date) must be existing nodes (entities and variables) or edges (properties), represented by DCIDs. Therefore, before you can provide observations, you need to find existing nodes/edges to reuse or define the ones you need.

### Variable-per-row schema

Data Commons uses a schema that is called "variable-per-row". This means that every distinct entity-variable pair must appear in a different row. Let's say your dataset contains the number of schools in U.S. cities, broken down by level (elementary, middle, secondary) and type (private, public), reported for each year (numbers are not real, but are just made up for the sake of example):


| CITY | YEAR | SCHOOL_TYPE | SCHOOL_LEVEL | COUNT |
|------|------|----------------|-------|
| San Francisco | 2023 | public | elementary | 300 |
| San Francisco | 2023 | public | middle | 300 |
| San Francisco | 2023 | public | secondary | 200 |
| San Francisco | 2023 | private | elementary | 100 |
| San Francisco | 2023 | private | middle | 100 |
| San Francisco | 2023 | private | secondary | 50 |
| San Jose | 2023 | public | elementary | 400 |
| San Jose | 2023 | public | middle | 400 |
| San Jose | 2023 | public | secondary | 300 |
| San Jose | 2023 | private | elementary | 200 |
| San Jose | 2023 | private | middle | 200 |
| San Jose | 2023 | private | secondary | 100 |

The measure here is a simple count; the set of things is "schools"; and the constraints are the type and levels of the schools, namely "public" and "private"; and "elementary", "middle" and "secondary". In Data Commons, all of these things are encoded as separate variables, with different constraint values. The _properties_ of school type and school level may already be defined in the Data Commons knowledge graph or you may need to define them. In a set of observations, for each school type and level, you would define separate "count" variables to represent each combination. (But see [Multi-entity variables schema](#multi) for an alternative.)

In our example, you would actually need 6 different variables:
* `Count_School_Public_Elementary`
* `Count_School_Public_Middle`
* `Count_School_Public_Secondary`
* `Count_School_Private_Elementary`
* `Count_School_Private_Middle`
* `Count_School_Private_Secondary`

Here's an example of how a set of observations would look:

| CITY | YEAR |  VARIABLE | VALUE |
|------|------|-----------|-------|
| geoId/0667000 | 2023 | Count_School_Public_Elementary | 300 |
| geoId/0667000 | 2023 | Count_School_Public_Middle | 300 |
| geoId/0667000 | 2023 | Count_School_Public_Secondary | 200 |
| geoId/0667000 | 2023 | Count_School_Private_Elementary | 100 |
| geoId/0667000 | 2023 | Count_School_Private_Middle | 100 |
| geoId/0667000 | 2023 | Count_School_Private_Secondary | 50 |
| geoId/06085 | 2023 | Count_School_Public_Elementary | 400 |
| geoId/06085 | 2023 | Count_School_Public_Middle | 400 |
| geoId/06085 | 2023 | Count_School_Public_Secondary | 300 |
| geoId/06085 | 2023 | Count_School_Private_Elementary | 200 |
| geoId/06085 | 2023 | Count_School_Private_Middle | 200 |
| geoId/06085 | 2023 | Count_School_Private_Secondary | 100 |

Because the measure is a simple count, there is no unit: the unit is the same as the thing being counted, in this case, schools.

Note that all non-numeric column values must be existing DCIDs.

## Statistical variables schema {#vars}

Before a statistical variable can be used in an observation, it must be defined as a node in the Data Commons knowledge graph. Data Commons already has thousands of statistical variables in its knowledge graph; you may be able to simply reuse or extend existing ones. Before creating a new variable, take a look at the [Statistical Variable Explorer](https://datacommons.org/tools/statvar){: target="_blank"} to check if you can use an existing variable to represent the data you are importing. This is important if you want to correctly link your data to data in Google Data Commons. In addition, if you ever plan to contribute your data to datacommons.org, it's very important to reuse variables as much as possible, to avoid creating unnecessary duplication that can lead to misleading query results.

But it's likely you'll need to define new statistical variables. To do so, you define them as new _nodes_ in Metacontent Format (MCF). When you define any node in Data commons, you explicitly assign it a DCID.

> **Note:** You cannot "override" a variable definition by changing the value of existing fields. If you need to override the values of existing fields, you should create a new variable, with a new DCID.

The most important concepts that pertain to statistical variables are:

* The `populationType`. This is who or what is being measured. It is often `Person` or a subclass of `Person`. But it could be a non-human population such as "commodity" or "establishment" or "event". 
* The `measuredProperty`. This is the attribute of the population that is being measured. For a `Person` population, it could be average age, education level, income etc. For a non-person population, it could be something like "revenue", "funding", "temperature", etc. Note that for pure counts of the population, there is no measured property.
* The `statType`. This is the mathematical aggregation operation that the variable represents. In many cases it is simply a `count`. If it is a ratio, the denominator must be represented by another existing variable.
* The `constraintProperties`, if relevant. These are the aforementioned dimensions by which observational data may be broken down. If constraint properties are present, then values for each property must also be specified in the variable definition.

Reusing our fake example from above, the variable `Count_School_Private_Secondary` would have these properties:

```
populationType: School
measuredProperty: n/a
statType: count
constraintProperties: schoolLevel, schoolType
schoolLevel: SecondarySchool
schoolType: PrivateSchool
```

To make these concepts more concrete, let's look at a real-life example from a WHO dataset that reports the [prevalence of smoking among adolescents](https://platform.who.int/data/maternal-newborn-child-adolescent-ageing/indicator-explorer-new/MCA/prevalence-of-current-cigarette-smoking-among-adolescents){: target="_blank"} (adolescents are age 13 - 17). Here is a small subset of the data.


| Indicator | Year | Country code | Country | Sex | Value |
|-----------|------|--------------|---------|-----|-------|
| Prevalence of current cigarette smoking among adolescents | 2018 | ARG | Argentina | Male | 15.5 |
| Prevalence of current cigarette smoking among adolescents | 2018 | ARG | Argentina | Female | 20 |
| Prevalence of current cigarette smoking among adolescents | 2018 | ARG | Argentina | Both sexes | 18 |
| Prevalence of current cigarette smoking among adolescents | 2022 | ARM | Armenia | Male | 17 |
| Prevalence of current cigarette smoking among adolescents | 2022 | ARM | Armenia | Female | 0 |
| Prevalence of current cigarette smoking among adolescents | 2024 | AUT | Austria | Male | 17.2 |
| Prevalence of current cigarette smoking among adolescents | 2024 | AUT | Austria | Female | 21.3 |
| Prevalence of current cigarette smoking among adolescents | 2024 | AUT | Austria | Both sexes | 19.5 |

Before you can model anything, it is often necessary to look more deeply at the metadata that accompanies the data. According to the definition on the web page, this indicator represents:

_Percentage of school-going adolescents of a specified age range who report smoking cigarettes either daily or occasionally. Numerator: Number of school going adolescents of a specified age range who report having smoked cigarettes either daily or occasionally. Denominator: Total number of school-going adolescents of this specified age range.

Clearly the population type here is "adolescent". (In this dataset, adolescents are defined as being in the age range of 13-17.) The measured property is the "prevalence of smoking". Finally, the stat type is a ratio: the percentage of adolescents who smoke vs. the total adolescent population.

Although there is only one indicator in this table, note that there is a breakdown by sex. Therefore, we'll need a constraint property for the "sex" dimension, and 3 different variables to represent that dimension: 1 variable for males, 1 variable for females, and 1 variable for both.

Since the value of non-numeric fields in a statistical variable should be an existing entity or property in the Data Commons knowledge graph, with a DCID, the next thing is to figure out whether there are existing entities or properties we can use to represent cigarette smoking, adolescents, and sex. It turns out that there are!

* Adolescence is represented by [`Adolescents`](https://datacommons.org/browser/Adolescents){: target="_blank"}, which is a member of the [`AgeGroupClassificationEnum`](https://datacommons.org/browser/AgeGroupClassificationEnum){: target="_blank"}.
* Sex is represented by an existing property, [`gender`](https://datacommons.org/browser/gender){: target="_blank"}, which is of type [`GenderType`](https://datacommons.org/browser/GenderType){: target="_blank"}, an enumeration. Its members [`Female`](https://datacommons.org/browser/Female){: target="_blank"} and [`Male`](https://datacommons.org/browser/Male){: target="_blank"} already exist as well.
* [`Smoking`](https://datacommons.org/browser/Smoking){: target="_blank"}, which is a member of the enumeration [`HealthBehaviorEnum`](https://datacommons.org/browser/HealthBehaviorEnum){: target="_blank"}.

Your dataset may require entities and properties that don't already exist in the graph; in that case you'll need to define them. See [Entity types and entities schema](#entities) for details.

Now we can define the new variable nodes in MCF, like this:

```
Node: dcid:Ratio_Smokers_Adolescents
typeOf: dcs:StatisticalVariable
name: "Prevalence of current cigarette smoking among adolescents"
description: "Percentage of all adolescents who are current cigarette smokers"
populationType: dcid:Adolescents
measuredProperty: dcid:Smoking
statType: dcid:Ratio
measurementDenominator: dcid:Count_Person_13To17Years

Node: dcid:Ratio_Smokers_Adolescents_Female
typeOf: dcs:StatisticalVariable
name: "Prevalence of current cigarette smoking among adolescents (female)"
description: "Percentage of adolescents who are current cigarette smokers among all female adolescents"
populationType: schema:Adolescents
measuredProperty: dcid:Smoking
statType: dcs:Ratio
constraintProperties: dcid:gender
gender: dcid:Female
measurementDenominator: dcid:Count_Person_13To17Years_Female

Node: dcid:Ratio_Smokers_Adolescents_Male
typeOf: dcs:StatisticalVariable
name: "Prevalence of current cigarette smoking among adolescents (male)"
description: "Percentage of adolescents who are current cigarette smokers among all male adolescents"
populationType: schema:Adolescents
measuredProperty: dcid:Smoking
statType: dcs:Ratio
constraintProperties: dcid:gender
gender: dcid:Male
measurementDenominator: dcid:Count_Person_13To17Years_Male
```
The order of nodes and fields within nodes does not matter.

### Required fields

The following fields are always mandatory:

* `Node`: This is the DCID of the entity you are defining. DCIDs can be a maximum of 256 characters long. It must be preceded by the prefix `dcid:`. 

   > Note: If you plan to contribute your data to Google Data Commons, DCIDs should follow the [DCID naming conventions](#naming).

* `typeOf`: In the case of a statistical variable, this is always `dcs:StatisticalVariable`.

* `name`: This is the descriptive, human-readable name of the variable. It should be concise and UI/chart-ready.

* `populationType`: This is the type of the thing being measured, and its value must be an existing `Class` or `Enumeration` type. In this example it is `schema:Person`. To get a full list of existing entity types, see the section [Search for existing entities](#search-entities). If the thing you are measuring does not exist in the knowledge graph, you will need to create a new [entity type](#entities) for it.

* `statType`: This is the measurement represented by this variable. It could be a count, an average, a rate, a ratio, etc. For historical reasons, stat type properties are dispersed around the graph: you can see some at  <https://datacommons.org/browser/StatisticalVariable>{: target="_blank"} and its older, deprecated counterpart <https://datacommons.org/browser/StatisticalPopulation>{: target="_blank"}, under the **domainIncludes** section of the page. Some stat types are part of various enums, such as [`BinaryOperatorEnum`](https://datacommons.org/browser/BinaryOperatorEnum){: target="_blank"}.

### Stat type-specific required fields

The following fields are sometimes required, depending on the stat type:

* `measuredProperty`: This is a property of the thing being measured. It must be defined as a `schema:Property` of the `populationType` you have specified. In this example, it is the prevalence of smoking. The node [`Smoking`](https://datacommons.org/browser/Smoking){: target="_blank"} is a member of the [`HealthBehaviorEnum`](https://datacommons.org/browser/HealthBehaviorEnum){: target="_blank"}, which is a property of `Person`. 
  
  To view the list of properties for a given `populationType`, you can do do either of the following:

  * Go to <code>https://datacommons.org/browser/<var>POPULATION_TYPE</var></code>, e.g. <https://datacommons.org/browser/Person>{: target="_blank"} and scroll to the **domainIncludes** section of the page. For example:

    ![domain incudes](/assets/images/custom_dc/customdc_screenshot9.png){: width="800"}

  * Use the [Node API](/api/rest/v2/node.html#wildcard), filtering on `domainIncludes` incoming arcs: <code>https://api.datacommons.org/v2/node?key=AIzaSyCTI4Xz-UW_G2Q2RfknhcfdAnTHq5X5XuI&nodes=<var>POPULATION_TYPE</var>&property=%3C-domainIncludes</code>. For example, do view all the properties for population type `Person`, do <https://api.datacommons.org/v2/node?key=AIzaSyCTI4Xz-UW_G2Q2RfknhcfdAnTHq5X5XuI&nodes=Person&property=%3C-domainIncludes>{: target="_blank"}.

  If there is no `measuredProperty` omit it. For example, `Count_Person` has no property being measured; it is just a count of the population. Generally, any variable with `a statType` of `count` doesn't have a `measuredProperty`.

* `measurementDenominator`: For variables with a `statType` of `ratio`, this is required. It refers to another statistical variable DCID. For example, for per-capita, the `measurementDenominator` is `Count_Person`. In the examples above, it is a variable that provides the base population that is measured against.

* `comparisonPeriod`: This is required for a variable measuring a change over time, such as a price or a growth rate. You can use members of the [`ComparisonPeriodEnum`](https://datacommons.org/browser/ComparisonPeriodEnum){: target="_blank"} to specify the time period. Supported values are `dcid:MonthOnChange`, `dcid:QuarterOnChange`, and `dcid:YearOnChange`.

### Optional fields

The following fields are always optional:

* `description`: A more detailed textual description of the variable. Although this is optional, it is highly recommended, as the description is used to generate embeddings for natural-language search.

* `measurementQualifier`: This is used to qualify the measurement in a more specific way, to express aspects such as temporal adjustments, aggregation periods, financial specifications, and so on. The value should be a member of an enumeration, such as:
  * Members of the [`StatAccumulationPeriodEnum`](https://datacommons.org/browser/StatAccumulationPeriodEnum){: target="_blank"} type: `dcid:Weekly`, `dcid:Monthly`, and `dcid:Annual`
  * Members of the [`CurrencyUnitStandardizationEnum`](https://datacommons.org/browser/CurrencyUnitStandardizationEnum){: target="_blank"} type: `dcid:LocalCurrency`, `dcid:StandardizedCurrency`.
  * Members of the [`EconomicMetricEnum`](https://datacommons.org/browser/EconomicMetricEnum){: target="_blank"} type: `dcid:Nominal`, `dcid:Gross`, `dcid:RealValue`, etc.

  Note: Don't use this field for additional constraints that should be specified as `constraintProperties`.

### Constraint properties

Additionally, you can specify any number of property-value pairs representing the constraints (known as `constraintProperties` in the schema) on the type identified by `populationType`. In our examples above, we use the constraint property `gender` which is an indirect property. Constraint property values are typically enumerations: [`GenderType`](https://datacommons.org/browser/GenderType){: target="_blank"} is an enum that serves as the type of `gender`.

You can look up existing properties as described in [Search for existing properties](#search-properties). If you don't find an existing property that suits your use case, you'll need to define one, as described in [Properties of variables](#propsvars).

### Key modelling decisions for variables

When you're modelling new variables, determining the population type, measured property, and so on, can be a grey area with many possible approaches. The following are suggestions for questions to ask during the modelling process.

{:.no_toc}
##### 1. What is the population type?

In the case of variables that count things, the population is usually easy to identify, for example, `Person`.  In other cases, the level of aggregation is not obvious, especially when the thing being measured is an abstract, macro-level, uncountable entity such as "government" or  "economy activity" or "ocean". Actual examples of such measurements are: gross domestic product, rainfall, debt, harvested area of land. In these cases, we recommend that you use the observed entity as the `populationType`, typically a place type. Here are some examples:


| Metric | `populationType` |
|--------|----------------|
| GDP | `Country` |
| government debt |  `Country` |
| annual rainfall | `State` |
| harvested land | `County` |


Other examples include measurements of actual places, such as land area, ocean depth, air quality, etc.

{:.no_toc}
##### 2. `constraintProperties` or separate `populationType`?

Constraint properties represent subsets of the population, or slices, broken down by different characteristics. Each slice, when added together, constitutes a total. For example, for a `Person` population, it could be various demographic attributes such as age, sex, race, language. For a `Patient` population it could be type of illness/injury, type of treatment/intervention, inpatient/outpatient, type of treating facility, etc. 

As soon as there is more than one value possible for a given slice, and adding the slices together constitutes a total, it should be a constraint ptoperty. Here are some examples:

| `populationType` | `measuredProperty` | constraint property | `possible values |
|------------------|--------------------|-----------------------|-------------------|
| `Person` | n/a | `sex` | `Male`, `Female` |
| place type | `electricityGeneration` | `energySource` | `Solar`, `Wind`, `Coal`, `Hydro` |
| place type | `landArea` | `landUse` | `Farm`, `Forest`, `Urban` |
| place type | `revenue` | `sector` | `Private`, `Public` |
| place type | `debt` | `debtor` | `Person`, `Household`, `Government` |

But what if the dataset only reports on a single value of a slice? In the example above, if only inpatients are included in the dataset, why create a patient type constraint property? In this case, it makes sense to consider the larger context of your data. If you think it will ever include other slices of the population, then make the property a constraint property of a more generic population, as in the `gender` constraint of the smoking examples above.

If you think it will never include another slice, then you may wish to keep things simple and just treat the slice as a (more specific) `populationType`. Revisiting the examples in the table above, if the dataset only reported on one value of the property, you could conceivably just define the following as population types and not use any constraint properties: `Women`, `SolarEnergy`, `Farmland`, `PrivateSector`, `GovernmentDebt`.

{:.no_toc}
##### 3. `measuredProperty` or `constraintProperties`?

If you're not sure whether a property should be a `measuredProperty` or a constraint property, use this rule of thumb: `measuredProperty` is the key attribute that's being applied to all members population being measured, while constraint properties are ways of slicing or breaking down the data into segments.  For example, if you were measuring the average age of a population, "age" would be a `measuredProperty` because it is the main metric being reported. But for a metric that counts the number of smokers in a population, it's the smoking behavior that is the key metric; the age of the members of the population is a secondary dimensions and hence a constraint property.

Another way of thinking about this is whether the property is "additive"; that is, if you sum all the values of the rows represented by constraint properties, it should result in a total for the population. A measured property applies generally to the total population and is not additive. Here are some examples:

| Property | Metric | `measuredProperty` or constraint property? |
|----------|--------|------------------------------------------|
| income | Average Income of a population | `measuredProperty` |
| income | Fertility rate of a population | constraint property |
| age | Average age of a population | `measuredProperty` |
| age | Rate of smoking in a population | constraint property |
| weight | Average birth weight of a population | `measuredProperty` |
| weight | Prevalence of diabetes in a population | constraint property |
| duration | Average duration of a patient hospital stay | `measuredProperty` |
| duration | Rate of unplanned hospital stays | constraintProperty |
| revenue | Annual yearly revenue of a company | `measuredProperty` |
| revenue | Average annual salary of employees of a company | constraintProperty |

## Observations schema {#obs}

Now that we have defined the variables, we can provide a set of observations that use them:

```csv
Indicator,Year,Country,Value
Ratio_Smokers_Adolescents_Female,2022,country/ALB,8
Ratio_Smokers_Adolescents_Male,2022,country/ALB,18
Ratio_Smokers_Adolescents,2016,country/ARE,8.1
Ratio_Smokers_Adolescents_Female,2016,country/ARE,5
Ratio_Smokers_Adolescents_Male,2016,country/ARE,11.3
Ratio_Smokers_Adolescents,2018,country/ARG,18
Ratio_Smokers_Adolescents_Female,2018,country/ARG,20
Ratio_Smokers_Adolescents_Male,2018,country/ARG,15.5
Ratio_Smokers_Adolescents_Female,2022,country/ARM,0
Ratio_Smokers_Adolescents_Male,2022,country/ARM,17
Ratio_Smokers_Adolescents,2017,country/ATG,1.4
Ratio_Smokers_Adolescents_Female,2017,country/ATG,1.2
Ratio_Smokers_Adolescents_Male,2017,country/ATG,1.5
Ratio_Smokers_Adolescents,2024,country/AUT,19.5
Ratio_Smokers_Adolescents_Female,2024,country/AUT,21.3
Ratio_Smokers_Adolescents_Male,2024,country/AUT,17.2
...
```

Note that the headings of the columns don't matter (you will map them to required names in a [configuration file](/dcp/data_prep.html#config)), but we'll give their canonical names below.

### Required columns

These columns are always mandatory:

* _OBSERVATION_ENTITY_ (`observationAbout`): This is the `Country` field in the sample above. It is the DCID of an existing entity in the Data Commons knowledge graph, typically a place. Note that `observationAbout` is just a special built-in column name. You can also have up to 3 custom entity columns, as described in [Multi-entity variables and observations](#multi).
    > **Note:** The type of entity in a single observations CSV file should be unique; do not mix multiple entity types in the same observations file. For example, if you have observations for cities and counties, put all the city data in one CSV file and all the county data in another one.

* _OBSERVATION_VARIABLE_  (`variableMeasured`): This is the `Indicator` field in the example. It is the DCID of an existing variable or node you have defined in MCF.

* _OBSERVATION_DATE_  (`observationDate`): The date of the observation. This should be in the format _YYYY_, _YYYY_-_MM_, or _YYYY_-_MM_-_DD_.

* _OBSERVATION_VALUE_ (`observationValue`): See [Observation values](#observation-values) for valid values of this column.

### Stat type-specific required columns

* [`unit`](/glossary.html#unit): The unit of measurement used in the observations. This is a DCID representing a currency, area, weight, volume, etc. For example, `SquareFoot`, `USD`, `Barrel`, etc. It should be present in observations that are not simple counts.

### Optional columns

These columns are always optional, and allow you to specify additional per-observation properties:

* [`observationPeriod`](/glossary.html#observation-period): The period of time in which the observations were recorded. This must be in ISO duration format, namely `P[0-9][Y|M|D|h|m|s]`. For example, `P1Y` is 1 year, `P3M` is 3 months, `P3h` is 3 hours.

* [`measurementMethod`](/glossary.html#measurement-method): The method used to gather the observations. This can be a random string or an existing DCID of [`MeasurementMethodEnum`](https://datacommons.org/browser/MeasurementMethodEnum){: target="_blank"} type; for example, `EDA_Estimate` or `WorldBankEstimate`.

### Observation values

Here are the rules for observation values:
- Variable values must be numeric. Do not include any special characters such as `*` or `#`.
- Zeros are accepted and recorded.
- For null or not-a-number values, we recommend that you use blanks. (The strings `NaN`, `NA`, and `N/A` are also accepted.) These values will be ignored and not displayed in any charts or tables.
- Do not use negative numbers or inordinately large numbers to represent NaNs or nulls.

## Entity types and entities schema {#entities}

When you define new variables, you may also need to define new non-entities or possibly entity types. There are various reasons to create new entities or entity types:
* Your data is aggregated for something else besides a geographical entity. This is the target of the `observationAbout` field in an observation. Examples of non-geographical entity types are `Hospital`, `PublicSchool`, `Company`, `BusStation`, `Campground`, `Library` etc.
* You are measuring a population (i.e. the `populationType` of a variable) that doesn't already exist in Data Commons. Examples could be hospital beds, consumer commodities, Olympic medals, oceans, etc.

An _entity type_ is a high-level concept, and is always represented as a [`Class`](https://datacommons.org/browser/Class){: target="_blank"} type. Schema.org and Data Commons define entity types for just about everything in the world; it's not that common that you would need to create a new entity type, unless you are working in a highly specialized domain. New entity types are defined in an MCF file. It may be the same file in which you define variables, or it can be a separate one.

An _entity_ is an instance of an entity type. For example, for `PublicSchool`, Google Data Commons has many U.S. schools in its knowledge graph, such as [`nces/010162001665`](https://datacommons.org/browser/nces/010162001665){: target="_blank"} (Adams Elementary School) or [`nces/010039000201`](https://datacommons.org/browser/nces/010039000201){: target="_blank"} (Wylam Elementary School). However, for other entity types, there are few, if any entity instances. For example, Data Commons has `Hospital` as a type, but no actual hospitals. There about 100 instances of `Company`, but you may want data for other companies besides those. New entities can be defined in either MCF or CSV files. If you have thousands of new entities, you will likely find it much easier to manage their definitions in a CSV file.

> **Note:** You should always reuse existing entity types and entities from base Data Commons rather than re-defining them. This way, you get all the properties already defined for those entities and all their linked nodes, and can more easily join with base data if needed. On the other hand, do not  "override" an entity/entity type definition by changing the value of existing fields. If you need to override the values of existing fields, you should create a new entity/entity type, with a new DCID.

In the previous data example, the primary entity of the observations was `Country` and we were able to reuse existing entities. Now let's look at a more complex example where we need to define 3 variables and several new entities. This example concerns yearly [hospital utilization data](https://data.chhs.ca.gov/dataset/hospital-annual-utilization-report){: target="_blank"} provided by the [California Department of Health Care Access and Information](https://hcai.ca.gov/){: target="_blank"}. Here is a small subset of the data:

| facility_no | facility_name | facility_address | facility_city | facility_county | facility_zip | year | total_inpatient_beds | total_inpatient_discharges | total_inpatient_days | total_inpatient_average_length_of_stay |
|------------|-----------------|-----------------|-----------------|--------------|-----------------|------------|--------|-------------|--------------|---------------|
| 106410782 | San Mateo Medical Center | 222 West 39th Avenue | San Mateo | San Mateo | 94403 | 2024 | 448 | 2746 | 112527 | 41.0 |
| 106410806 | Kaiser Foundation Hospital - South San Francisco | 1200 El Camino Real | South San Francisco | San Mateo | 94080 | 2024 | 120 | 6172 | 26154 | 4.2 |
| 106410817 | AHMC Seton Medical Center | 1900 Sullivan Avenue | Daly City | San Mateo | 94015 | 2024 | 256 | 5897 | 23027 | 3.9 |
| 106410828 | AHMC Seton Medical Center Coastside | 600 Marine Boulevard | Moss Beach | San Mateo | 94038 | 01/14/2024 | 121 |
| 106410852 | Mills-Peninsula Medical Center | 1501 Trousdale Drive | Burlingame | San Mateo | 94010 | 2024 | 301 | 14208 | 64553 | 4.5 |
| 106410891 | Sequoia Hospital | 170 Alameda De Las Pulgas | Redwood City | San Mateo | 94062 | 2024 | 184 | 4390 | 16762 | 3.8 |
| 106414139 | Kaiser Foundation Hospital - Redwood City | 1100 Veterans Blvd. | Redwood City | San Mateo | 94063 | 2024 | 153 | 7658 | 25379 | 3.3 |

This dataset contains information about the entities (hospitals) at which the observations are aggregated, and observations for 4 different indicators about inpatient utilization:

* `total_inpatient_beds`
* `total_inpatient_discharges`
* `total_inpatient_days`
* `total_inpatient_average_length_of_stay`

The first two indicators report on population types that don't already exist in Data Commons: hospital beds and inpatient discharges. The latter corresponds to the number of stays. Let's first look at how we can represent those populations.

### Entity types schema

This dataset reports on hospital bed capacity and the data is aggregated per-hospital. There is an existing [`Hospital`](https://datacommons.org/browser/Hospital){: target="_blank"} class so we can reuse that. There is an existing [`Bed`](https://datacommons.org/browser/Bed){: target="_blank"} class in Data Commons and schema.org. However, we might want to define something more specific to represent "hospital bed". We could create a new class like this:

```
Node: dcid:HospitalBed
typeOf: schema:Class
name: "Hospital bed"
subClassOf: dcid:Bed
description: "A bed permanently allocated to a hospital"
```

We also need to define a new class to capture the concept of a "patient stay" (or "visit"), as this is an important measure of hospital utilization:

```
Node: dcid:HospitalStay
typeOf: schema:Class
name: "Inpatient hospital stay"
subClassOf: dcs:PlaceVisitEvent
description: "A time spent in hospital as an inpatient, longer than one day."
```

For entity types, an MCF block definition must include the following fields:

* `Node`: This is the DCID of the entity you are defining. DCIDs can be a maximum of 256 characters long. It must be preceded by the prefix `dcid:`. 
* `name`: This is the descriptive, human-readable name of the variable.
* `description`: A one-sentence description that provides more context on the entity.
* `typeOf`: For an entity type, this must be `schema:Class`.
* `subClassOf`: To link your new entity type to existing types in the knowledge graph, this can be any existing class that can act as a parent. This inserts the entity type into a class hierarchy. You may also define sub-types of types you define, by using this field to indicate the parent class.

### Entities schema

Now let's walk through the process of defining the actual entities you might need for your data. You can define entities in both MCF files or CSV files, but CSV is generally much more convenient, so we will only provide examples of CSV here. (You can easily convert these to MCF if desired.)

Continuing our example of hospitals in California, although Google Data Commons already has a [`Hospital`](https://datacommons.org/browser/Hospital){: target="_blank"} class, you'll notice that there are no actual hospitals in the knowledge graph. The first step is to add definitions for hospital entities. 

In the source data, the entities and observations are provided in the same CSV file. But in Data Commons, we need to separate them. Here's how an entities CSV file might look. The `hospitalId` is a number that uniquely identifies California hospitals, which we can use as the DCIDs. 

```csv
type,hospitalId,hospitalName,hospitalAddress,City,zip,County
dcid:Hospital,106410817,AHMC Seton Medical Center,1900 Sullivan Avenue,dcid:geoId/0617918,94015,dcid:geoId/06081
dcid:Hospital,106410828,AHMC Seton Medical Center Coastside,600 Marine Boulevard,dcid:geoId/0649446,94038,dcid:geoId/06081
dcid:Hospital,106414139,Kaiser Foundation Hospital - Redwood City,1100 Veterans Blvd.,dcid:geoId/0660102,94063,dcid:geoId/06081
dcid:Hospital,106410806,Kaiser Foundation Hospital - South San Francisco,1200 El Camino Real,dcid:geoId/0673262,94080,dcid:geoId/06081
dcid:Hospital,106410852,Mills-Peninsula Medical Center,1501 Trousdale Drive,dcid:geoId/0609066,94010,dcid:geoId/06081
dcid:Hospital,106410782,San Mateo Medical Center,222 West 39Th Avenue,dcid:geoId/0668252,94403,dcid:geoId/06081
dcid:Hospital,106410891,Sequoia Hospital,170 Alameda De Las Pulgas,dcid:geoId/0660102,94062,dcid:geoId/06081
...
```

Here are the important points to note in this example:

* You can mix multiple entity types in one CSV file; you specify the type of the row in one column, in this example called `type`. In this example, there is only one type, but it could be possible to have two types, such as, say, `PublicHospital` and `PrivateHospital`. (Or see the section on [Properties and enumerations schema](#props) for another hospital category you could use in this way.)
* You must have one column that defines DCIDs for the entities. Here we use the `hospitalId`.
* Each entity CSV file can contain as many columns as you need to define various properties of the entity.
* Columns can be in any order, with any heading. Even the column defining the DCIDs does not need to be first; you will identify the column to use for DCIDs in the [configuration file](/dcp/data_prep.html#config).
* For any cells that reference existing entities, if you want to link your entities to them, you must specify them by DCID, with the prefix `dcid:`. If you don't use a DCID, they will be considered as `text` fields in the nodes created.

> **Important:** Whenever you want to link properties of entities you are defining to existing entities, the cell values must contain DCIDs of the relevant entities. To look up geographical entity DCIDs, see [Find the DCID for a place or variable](/data_model.html#find-dcid). To look up non-geographical entity DCIDs, see [Search for existing non-geographical entities](#search-entities).

### Variables for new entities

Now we can define the variables:

```
Node: dcid:Count_HospitalBeds
typeOf: schema:StatisticalVariable
name: "Total number of inpatient beds utilized in the calendar year"
populationType: dcid:HospitalBed
statType: dcs:count

Node: dcid:Count_InpatientDischarges
typeOf: schema:StatisticalVariable
name: "Total number of inpatient discharges"
description: "Total number of inpatient discharges over the entire year"
populationType: dcid:HospitalStay
statType: dcs:count

Node: dcid:Count_Days_Inpatients
typeOf: schema:StatisticalVariable
name: "Total number of days of all inpatients in hospital"
description: "Total number of days for all inpatient stays over the entire year"
populationType: dcid:HospitalStay
measuredProperty: dcid:duration
statType: dcs:count

Node: dcid:Mean_Duration_HospitalStay_Inpatients
typeOf: schema:StatisticalVariable
name: "Average length of stay of all inpatients in hospital"
description: "Mean length of stay, in days, of all inpatient stays over the entire year. Calculated as the total number of patient days divided by the number of patient discharges."
populationType: dcid:HospitalStay
measuredProperty: dcid:duration
statType: dcs:meanValue
```

Note that if the dataset also included data about outpatients, you would probably want to have a constraint property defined for "patient type", and have different variables for `patientType: outpatient` and `patientType: inpatient`. To define such a property, see [Properties of variables](#propsvars).

Just like for geographical entities, you provide observations for these variables in a CSV file. The CSV observations file uses the same variable-per-row format and [column headings](#obs) as places: the indicators have to appear in separate rows and not columns. The only difference from a place-based CSV is that the entity column contains the DCIDs of the entities you have defined in a separate CSV (or MCF) file, instead of places. In our example, the DCIDs are the facility IDs of the hospitals. We also add a unit (days) where it's relevant and the observation period of one year.

```csv
hospital_id,year,variable,value,unit,observationPeriod
106410782,2024,Count_HospitalBeds,448,,P1Y
106410782,2024,Count_InpatientDischarges,2746,,P1Y
106410782,2024,Count_Days_Inpatients,112527,,P1Y
106410782,2024,Mean_Duration_HospitalStay_Inpatients,41,Day,P1Y
106410806,2024,Count_HospitalBeds,120,,P1Y
106410806,2024,Count_InpatientDischarges,6172,,P1Y
106410806,2024,Count_Days_Inpatients,26154,Day,P1Y
106410806,2024,Mean_Duration_HospitalStay_Inpatients,4.2,Day,P1Y
...
```

## Properties and enumerations schema {#props}

In addition to defining new entities and entity types, you may also need to define new _properties_. Previously we have seen the use of constraint properties on statistical variables. Properties are defined as attributes of classes; the classes to which they apply is specified by a concept called `domainIncludes`.

### Properties of entities

As an example, the California Department of Health Care Access and Information (HCAI) defines different license categories for hospitals, including these 3:
* General Acute Care
* Acute Psychiatric
* Chemical Dependency Recovery Hospital

The most common way of representing such properties, where values are mutually exclusive, is by defining an enumeration. Here's how we would define the license category enum:

```
Node: dcid:HospitalCategoryEnum
typeOf: schema:Class
name: "Hospital license category"
subClassOf: schema:Enumeration
description: "The HCAI (Department of Health Care Access and Information) license category designation"

Node: dcid:GeneralAcuteCareHospital
typeOf: dcid:HospitalCategoryEnum
name: "General acute care hospital"
description: "A hospital that provides 24-hour inpatient care, including the following basic services: medical, nursing, surgical, anesthesia, laboratory, radiology, pharmacy, and dietary services."
specializationOf: dcid:Hospital

Node: dcid:AcutePsychiatricHospital
typeOf: dcid:HospitalCategoryEnum
name: "Acute psychiatric hospital"
description: "A hospital that provides 24-hour inpatient care for mentally disordered, incompetent, or other patients, including the following basic services: medical, nursing, rehabilitative, pharmacy, and dietary services."
specializationOf: dcid:Hospital

Node: dcid:ChemicalDependencyRecoveryHospital
typeOf: dcid:HospitalCategoryEnum
name: "Chemical dependency recovery hospital"
description: "A hospital that provides 24-hour inpatient care for persons who have a dependency on alcohol and/or other drugs. including basic services such as patient counseling services, and dietetic services."
specializationOf: dcid:Hospital

Node: dcid:hospitalCategory
typeOf: schema:Property
name: "Hospital license category"
domainIncludes: dcid:Hospital
rangeIncludes: dcid:HospitalCategoryEnum
description: "The HCAI (Department of Health Care Access and Information) license category designation"
```

These are the important fields to note:

* `name` and `description` are always required for enum and property nodes.
* For the node representing the enum itself, it must be of type `Class` and must be a subclass of `Enumeration`.
* For the nodes representing the allowed values of the enum, they must be of the type you have defined as the enum. They must also specify a `specializationOf` field, which is akin to the `subClassOf` field for a class/entity type.
* For the node representing the property, it must be of type `Property` and must specify:
  * `domainIncludes`, which specify the entity type to which the property can be applied. In this case, it is any entity of `Hospital` type.
  * `rangeIncludes`, which specify the allowable types of the property. In this case, it is the hospital category enum.

Then, you could add the `hospitalCategory` property as a column in your entity definition CSV. For example:

```
hospitalId,hospitalName,hospitalAddress,City,zip,County,hospitalCategory
106410817,AHMC Seton Medical Center,1900 Sullivan Avenue,geoId/0617918,94015,geoId/06081,GeneralAcuteCare
106410828,AHMC Seton Medical Center Coastside,600 Marine Boulevard,geoId/0649446,94038,geoId/06081,GeneralAcuteCare
...
```

### Properties of variables {#propsvars}

In the example dataset above, there is only data about inpatients. But if our dataset also included data about outpatients, we would probably want to have a constraint property for the patient type. In that case, we'd first need to create a `Patient` class if it doesn't already exist. 

```
Node: dcid:Patient
name: "Patient"
typeOf: schema:Class
subClassOf: dcs:Person
description: "Patient of any type of medical facility"
```

Now we'd define an enum that would define the allowable values of a `patientType` property:

```
Node: dcid:PatientTypeEnum
name: "Patient type enum"
typeOf: schema:Class
subClassOf: schema:Enumeration

Node: dcid:Inpatient
name: "Inpatient"
typeOf: dcid:PatientTypeEnum
description: "Patient who is kept in a medical facility for more than one day"
specializationOf: dcid:Patient

Node: dcid:Outpatient
name: "Outpatient"
typeOf: dcid:PatientTypeEnum
description: "Patient who is kept in a medical facility for less than one day"
specializationOf: dcid:Patient
```

Now we can finally define the property that can be used in `constraintProperties` in a variable:

```
Node: dcid:patientType
name: "Patient type"
typeOf: schema:Property
domainIncludes: dcs:StatisticalVariable,dcs:StatVarObservation
rangeIncludes: dcid:PatientTypeEnum
```

Now a variable can include the following:
```
Node: dcid:MyVariable
typeOf: StatisticalVariable
...
constraintProperties: dcid:patientType
patientType:Inpatient
```

For another example of defining a new property and enum values that are used as `constraintProperties` in variables, see the [CMS_hospital_data](https://github.com/datacommonsorg/datacommons/tree/main/samples/CMS_hospital_data){: target="_blank"} sample in the Data Commons Github repo.


### Key modelling decisions for properties

{:.no_toc}
#### New class or enum value? 

This decision is similar to the decision regarding `constraintProperties`/`populationType` for variables. The decision essentially boils down to two considerations:
* Whether a given property only has a single value or can have multiple values. For example, if you are only ever studying inpatient hospitals and will never have data about outpatients, it's probably sufficient to just declare an `Inpatient` class.
* If the property can have multiple values, whether those values will ever be used in comparison or aggregation. For example, perhaps your dataset includes data about both inpatients and outpatients. However, if the indicators for both types of patients entirely separate and there is no possibility of ever aggregating observations, then it is again simpler to just declare `Inpatient` and `Outpatient` classes. If, on the other hand, you have an indicator that breaks down the data into inpatient and outpatient segments, then you will want to create a "patient type" enum. 

## Multi-entity variables and observations schema {#multi}

Multi-entity observations allow you to specify up to 3 different entity types in a single observation. This is specifically for the case in which observations inherently involve reciprocal relationships, where it doesn't make sense to break down the data by entity. A concrete common example is data involving two or more countries, such as a source and destination country. Other examples might include lenders and borrowers; buyers and sellers; awarders and awardees. In many scenarios involving these bilateral relationships, the second entity is not like a constraint property because it doesn't represent a slice of the total data. That is, the observations are indivisible.

> **Tip**: Although this is not the primary use case for multi-entity variables, you may also use them in the case that constraint properties have a high cardinality of possible values and would result in an explosion of hundreds of statistical variables. 

Here is an example that illustrates this scenario. The [University of Denver Pardee Institute's Diplometrics dataset](https://korbel.du.edu/pardee/diplomatic-representation/){: target="_blank"} categorizes the level of diplomatic relationships between countries. The dataset defines an index based on two measures, an embassy code that defines the bureaucratic presence, and a "focus" code which describes the level of focus dedicated to the mission. The index consists of 6 discrete values between 0 and 1. (The details are available at <https://dataverse.harvard.edu/file.xhtml?fileId=10756861&version=3.0>.) Clearly there are no additive or aggregatable values in this dataset. Here is a small subset of the data.

| SendingCountry | DestinationCountry | Year | LevelOfRepresentation |
|-----------------------|---------------------------|--------|---------------------------------|
| Afghanistan | Sweden | 2025 | 0.75 |
| Afghanistan | Switzerland | 2025 | 1 |
| Afghanistan | Tajikistan | 2025 | 1 |
| Afghanistan | Turkey | 2025 | 1 |
| Afghanistan | Turkmenistan | 2025 | 0.75 |
| Afghanistan | United Arab Emirates | 2025 | 1 |
| Afghanistan | Uzbekistan | 2025 | 1 |
| Albania | Australia | 2025 | 0.75 |
| Albania | Austria | 2025 | 1 |
| Albania | Belgium | 2025 | 1 |
| Albania | Bosnia and Herzegovina | 2025 | 1 |
| Albania | Brazil | 2025 | 1 |
| Albania | Bulgaria | 2025 | 1 |
| Albania | Canada | 2025 | 1 |

There is no way to represent each sending or destination country as a constraint property because each measurement is completely independent of every other one. This is an excellent candidate for a multi-entity variable. Furthermore, if you were to use `constraintProperties` for one of the countries, you would have 300 different variables for every country represented.

To define a multi-entity variable, you specify the observation entities as `observationProperties`. In this case, the two properties are `sendingCountry` and `destinationCountry`. (For the `populationType` we can reuse the existing class `Embassy`; for the `measuredProperty`, let's assume that we've created a new property called `diplomaticRepresentation`.)

```
Node: dcid:sendingCountry
typeOf: schema:Property
name: "Sending country"
domainIncludes: dcid:StatisticalVariable
rangeIncludes: dcs:Country

Node: dcid:destinationCountry
typeOf: schema:Property
name: "Destination country"
domainIncludes: dcid:StatisticalVariable
rangeIncludes: dcs:Country
```

Now we can define the variable as follows:

```
Node: dcid:Index_DiplomaticRepresentation_Embassy
typeOf: dcs:StatisticalVariable
name: "Diplomatic level of representation index"
populationType: dcs:Embassy
measuredProperty: dcid:diplomaticRepresentation
statType: dcs:index
observationProperties: dcid:destinationCountry, dcid:sendingCountry
```

Finally, for multiple-entity observations, you add a column for each observation property you have defined (in addition to the other [standard required and optional columns](#obs)). The CSV file could look like this:

```
SendingCountry,DestinationCountry,Year,Variable,Value
country/AFG,country/SWE,2025,Index_DiplomaticRepresentation_Embassy,0.75
country/AFG,country/CHE,2025,Index_DiplomaticRepresentation_Embassy,1
country/AFG,country/TJK,2025,Index_DiplomaticRepresentation_Embassy,1
country/AFG,country/TUR,2025,Index_DiplomaticRepresentation_Embassy,1
country/AFG,country/TKM,2025,Index_DiplomaticRepresentation_Embassy,0.75
country/AFG,country/ARE,2025,Index_DiplomaticRepresentation_Embassy,1
country/AFG,country/UZB,2025,Index_DiplomaticRepresentation_Embassy,1
country/ALB,country/AUS,2025,Index_DiplomaticRepresentation_Embassy,0.75
country/ALB,country/AUT,2025,Index_DiplomaticRepresentation_Embassy,1
country/ALB,country/BEL,2025,Index_DiplomaticRepresentation_Embassy,1
country/ALB,country/BIH,2025,Index_DiplomaticRepresentation_Embassy,1
country/ALB,country/BRA,2025,Index_DiplomaticRepresentation_Embassy,1
country/ALB,country/BGR,2025,Index_DiplomaticRepresentation_Embassy,1
country/ALB,country/CAN,2025,Index_DiplomaticRepresentation_Embassy,1
```

As usual, the heading columns can be whatever you want; they don't have to match the edges you defined in MCF, as you will map them in the [configuration file](/dcp/data_prep.html#config). 

On the other hand, every value of an observation property column must already exist in the Data Commons database. In this case, we are using countries, which are already defined. For some other property, you may have to add entities for all the values.

> **Note:** The observation properties are required to be present in all observations using this variable. If there are observations (rows) missing values for any observation property, your data may be corrupted. Do not include observations that don't provide values for all required properties in a given CSV file. Instead, create a separate variable with the columns that are present, and provide the observations in a separate CSV file.

### Key modelling decisions

{:.no_toc}
#### observationProperties or constraintProperties?

Similar to question 1, if there is more than one property, do they represent slices of the population being measured, or are they inseparable observation entities? The clearest test is whether the observations can be broken down into additive categories. If they can, likely you should use `constraintProperties`. On the other hand, if it's possible to break them down but not useful for the dataset in question, then you want `observationProperties`. Here are some examples:


| Metric |  Entities/Properties | observationProperties or constraintProperties? |
| 

Test T8 — question: Indicator slice or observed entity?
Slice → constraintProperty: Demographics (gender: Female), statuses (employmentStatus: Unemployed), diseases (healthOutcome: Diabetes, ICD-10), taxonomies (naics 2–6-digit, occupation, energySource, cropType).
Observed entity → observationAbout / observationProperty: Places, bilateral partnerCountry, origin, destination (US → China exports: goodsType: Merchandise on StatVar; observationAbout: country/USA, partnerCountry: country/CHN on Obs ⚠️ Pipeline support pending), companies, and facilities (emissions by company or facility use same sumValue StatVar as county total; observationAbout: <facility> rolls up facility → county → state).


{: #naming}
## Naming conventions

### Case

* Variable DCIDs should be in PascalCase with underscores between properties.
* Class and enum DCIDs should be in PascalCase 
* Property DCIDs should be in camelCase

### Quoting
All values that do not reference another node must be in quotation marks.

### Namespacing
All fields that reference another node in the graph must be prefixed by `dcid:` or `dcs:` or `schema:`. Use the following guidelines to determine which to use:

* If the node exists in [schema.org](https://schema.org/docs/schemas.html){: target="_blank"} (you can look them up in the **Term Finder**), use `schema`.
* If the node exists in the core Data Commons schema, [dcschema.mcf](https://github.com/datacommonsorg/schema/blob/main/core/dcschema.mcf){: target="_blank"}, use `dcs`.
* Otherwise, use `dcid` for all others.

### Variable names

Variable names should be no more than 80 characters. (256 characters is a hard limit.)
* For a basic variable without `measurementQualifier` or `measurementDenominator` properties, it should look like this:

  _`[measurementQualifier]_statType_[measuredProperty]_populationType[_constraintValue1_constraintValue2]`_

  Example: `GrowthRate_Amount_GrossDomesticProduction_`

* For a variable with a `measurementQualifier` property, add the value to the prefix. Examples:
  * `Annual_Average_RetailPrice_Electricity`
  * `Annual_Average_Wage`
* For a variable with a `measurementDenominator` property, add the suffix `AsAFractionOf_`_`measurementDenominator`_. Examples:
  * `Count_Death_Female_AsAFractionOf_Count_Person_Female`
  * `Difference_Between_Median_Male_And_Female_Wages_AsAFractionOf_Median_Male_Wages`
* Multiple constraint values should be ordered according to the alphabetical precedence of the property name. For example, the property `gender` precedes `race` alphabetically, so constraint value `Male` would come before constraint value `AsianAlone`. For example: `Count_Person_Male_AsianAlone`.

## Search for existing entities, enums and properties

{: #search-entities}
### Search for existing non-geographical entity types and entities

It is currently not possible to get a full list of entity types or entities in the datacommons.org website browser. To do a complete search for an entity type or entity, you need to use the REST or Python APIs.

To search using the REST APIs:

1. Use the Node API through your browser to get a complete list of entity types: see [Get a list of all existing entity types](/api/rest/v2/node.html#list-entity-types) in the REST API V2 reference. Be sure to set the `nextToken` parameter until you find the relevant entity type or no `nextToken` is returned in the response. 
1. If you find a relevant entity type, note the DCID of the entity type of interest. The DCID of entity types is usually a meaningful name, capitalized, such as `Hospital` or `PowerPlant` or `PublicSchool`.
1. Use the Node API through your browser to look up all incoming arcs by the `typeOf` property:

    <pre>https://api.datacommons.org/v2/node?key=AIzaSyCTI4Xz-UW_G2Q2RfknhcfdAnTHq5X5XuI&nodes=<var>ENTITY_TYPE</var>&property=<-typeOf</pre>
    _ENTITY_TYPE_ is the DCID you've obtained in the previous step, such as `Hospital` or `PublicSchool`. For example:

    ```
    https://api.datacommons.org/v2/node?key=AIzaSyCTI4Xz-UW_G2Q2RfknhcfdAnTHq5X5XuI&nodes=PublicSchool&property=<-typeOf
    ```

1. If your entity is listed, note its DCID.

To search using the Python APIs:

1. Start your Python interactive environment and [create a client for Google Data Commons](/api/python/v2/index.html).
1. Call the `Node` method `fetch_all_classes`: see [Get node properties](https://docs.datacommons.org/api/python/v2/node.html#fetch_all_classes) for details. (Tip: Use the `to_dict()` method on the response to get readable output.) 
1. If you find a relevant entity type, note the DCID of the entity type of interest. The DCID of entity types is usually a meaningful name, capitalized, such as `Hospital` or `PowerPlant` or `PublicSchool`.
1. Use the `fetch_property_values` method to find all the instances of the type:

    <pre>client.node.fetch_property_values(node_dcids="<var>ENTITY_TYPE</var>", properties="typeOf", out=False)</pre>
    _ENTITY_TYPE_ is the DCID you've obtained in the previous step. For example:

    ```
    client.node.fetch_property_values(node_dcids="PublicSchool", properties="typeOf", out=False)
    ```
1. If your entity is listed, note its DCID. 

### Search for existing enums {#search-enums}

To search using the datacommons.org website:

1. Go to <https://datacommons.org/browser/Enumeration>{: target="_blank"}.
1. Scroll to the **subClassOf** section.

   ![Data Commons browser](/assets/images/dcp/enum_browser.png){: width="900"}

To search using the REST APIs:

Use the Node API through your browser to get a complete list of enums: enter <https://api.datacommons.org/v2/node?key=AIzaSyCTI4Xz-UW_G2Q2RfknhcfdAnTHq5X5XuI&nodes=Enumeration&property=%3C-subClassOf>{: target="_blank"}.

To search using the Python APIs:

1. Start your Python interactive environment and [create a client for Google Data Commons](/api/python/v2/index.html).
1. Call the `Node` `fetch` method to get all nodes that are subclasses of `Enumeration`:

  ```python
  client.node.fetch(node_dcids=["Enumeration"], expression="<-subClassOf")
  ```

### Search for existing properties {#search-properties}

To search using the datacommons.org website:

1. Go to <https://datacommons.org/browser/Property>{: target="_blank"}.
1. Scroll to the **typeOf** section.

   ![Data Commons browser](/assets/images/dcp/property_browser.png){: width="900"}

To search using the REST APIs:

Use the Node API through your browser to get a complete list of properties: enter <https://api.datacommons.org/v2/node?key=AIzaSyCTI4Xz-UW_G2Q2RfknhcfdAnTHq5X5XuI&nodes=Property&property=%3C-typeOf>{: target="_blank"}.

To search using the Python APIs:

1. Start your Python interactive environment and [create a client for Google Data Commons](/api/python/v2/index.html).
1. Call the `Node` `fetch` method to get all nodes that have the type `Property`:

  ```python
  client.node.fetch(node_dcids=["Property"], expression="<-typeOf")
  ```
