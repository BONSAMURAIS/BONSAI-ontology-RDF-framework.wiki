# Domain and Purpose definition:

The BONSAI dataset and its accompanying ontology describe entities that play important roles in representing the environmental impacts associated with all the stages of a product's life.

To identify the entities and concepts that are expected we defined a number of competency questions (the same are used in the evaluation process as well). 

## Example competency questions include: 

### Querying the core `[C]` database alone (noting that the core observations/datapoints are "flows"):

* **C_Q1)** What is the direct input flow of flow-object `F` to activity `A` measured by flow-property `P` in location `L` in the time period `T` under macro-economic scenario `S`?

   _Example: What is the direct input of coal to steel production measured by dry mass in Germany in year 2020 under the Business-as-Usual scenario?_

* **C_Q2)** What is the direct output flow of flow-object `F` from activity `A` measured by flow-property `P` in location `L` in the time period `T` under macro-economic scenario `S`?

   _Example: What is the direct output of steel from steel production measured by EUR2011 nominal value in Germany in year 2020 under the Business-as-Usual scenario?_

* **C_Q3)** What is the determining flow of activity `A` in location `L` in the time period `T` under macro-economic scenario `S`?

   _Example: What is the determining flow of soybean mills in Brazil in year 2020 under the Business-as-Usual scenario?_

* **C_Q4)** What is the difference between input flows and output flows of flow-property `P` for activity `A` in location `L` in the time period `T` under macro-economic scenario `S`?

   _Example: What is the difference between input flows and output flows of dry mass for all activities globally in year 2020 under the Business-as-Usual scenario?_

* **C_Q5)** Is the flow-object `F` a determining flow for any activity `A` ?

   _Example: Is this electricity production a determining flow for any activity?_
   _Note:_ **C_Q5** is an instance of **C_Q3**_


* **C_Q6)** What is the amount of flow-object `F` emitted as output during the time period `T` ?

   _Example: What is the amount of the emission of landfill gas during 2019?_
   _Note:_ **C_Q6** is an instance of **C_Q2**_


* **C_Q7)** How is the flow-object `F` quantified / Which units of measure are used for `F` ?
   _Example: How is energy production quantified?_eL
   _Note: **C_Q7** can be obtained as an instance of either of **C_Q1**_

* **C_Q8)** Does the input and output of flow objects follow mass balance?
   _Example: Iron ore and coal input used to produce steel, blast furnace gas, carbon dioxide_

* **C_Q9)** Is output flow required for activity of type 'stock'?
   _Example: Output of a landfill_


### Querying the core database together with a system model `[M]` algorithm (for creating product footprints):

* **M_Q1)** What is the additional input flow of flow-object `F` to activity `A` measured by flow-property `P` in location `M` in the time period `T` resulting from a demand of flow-object `G` in location `M` in the time period `U`, all under macro-economic scenario `S`?

  _Example: What is the additional input of surface water to steel production measured by wet mass in Germany in year 2020 resulting from a demand of 100 square meter of office building in Spain in year 2019 under the Business-as-Usual scenario?_

* **M_Q2)** What is the additional output flow of flow-object `F` from activity `A` measured by flow-property `P` in location `M` in the time period `T` resulting from a demand of flow-object `G` in location `M` in the time period `U`, all under macro-economic scenario `S`?

  _Example: What is the additional radiative forcing from the atmospheric energy transfer measured by power per area globally in year 2020 resulting from a demand of 100 square meter of office building in Spain in year 2019 under the Business-as-Usual scenario?_


### Possible and relevant queries, but not related to the core `[NC]`

* **NC_Q1)** What is the location of the agent performing the activity `A`?

    _Example: where is the power plant for energy production located?_

* **NC_Q1)** What other agents performing the same type of activity `TA` of agent `AG` are present in the same location `L` ?

     _Example: Agents involved in energy production in Germany?_


## Analysis

The competency questions highlight the centrality of two concepts: the **Flow/Flow-Object** (e.g., some steel being produced, some coal being consumed) and the associated **Activity** (the production of steel).
In product footprinting and LCA models, each activity is a __consequence__ of a specific determining flow (e.g., the activity of steel production is a consequence of the demand for the flow of steel), while some other flows are subordinate (e.g., the consumption of coal and the CO2 emission in steel production).

In particular, we _identified the important terms_ which will be mapped to top-level classes (see also BONSAI [glossary](https://github.com/BONSAMURAIS/bonsai/wiki/Glossary/)): 

* **Activity** is the act of doing within a temporal interval, this includes both human activities (e.g.,  production, consumption, and market activities) and environmental mechanisms (e.g., radiative forcing, deposition, pollination).

* **Stock accumulation** is defined as a type of activity where flow objects are stored (as opposed to "stock" as a balancing item). 

* **Agent** is defined as an entity (person or thing) that performs an activity. An agent has a specific location and the location of the activity is also determined by the agent performing it.

* **Flow-object** is defined as an entity that is able to be exchanged between two activities, produced or consumed by activities, or stored by a (stock accumulation) activity.

* **Flow** is defined as a specified flow-object that is produced or consumed by a specified activities, exchanged between two specified activities or stored by a specified stock accumulation activity.

* **Determining Flow** is a specific flow of an activity for which a change in demand or supply will affect the activity level (such as its production volume or extent). All other output flows are co-produced by or demanded for in that specific activity but do not determine its existence. The determining flow is the cause of the activity while all other flows are caused by it. Usually a change in the determining flow for an activity will affect the quantity of all other flows involved.

We expect more classes being added for classification reasons (e.g., activity sub-types), but we purposefully restricted our core to as few classes as possible to facilitate data integration and interoperability.


## Relevant ontologies
We identified a set of relevant ontologies and databases in complementary domains:

* [Units of measure: www.ontology-of-units-of-measure.org](www.ontology-of-units-of-measure.org), 
* [Time: www.w3.org/TR/owl-time/](www.w3.org/TR/owl-time),
* [GeoNames](http://www.geonames.org/ontology/documentation.html).

We note that we have explicitly established mappings with other interconnected ontologies and vocabularies (e.g., Schema.org) in order to foster data integration, discovery, and alignment.

## Data Extraction, Ontology  Evaluation, and Documentation:
The appropriateness of the ontology has to be tested by a technical evaluation where domain experts assessed the correctness and expressive power of the available definition against the reference dataset. 

A conversion tool has to be developed to process the EXIOBASE data and produce the corresponding RDF data.

The set of competency questions have to be revised and used, with corresponding SPARQL queries, to verify the appropriateness of the model.

The ontology and the dataset are to be accompanied with documentation that describes among others, the ontology purpose, class definitions, description of class properties, and evaluation. 

