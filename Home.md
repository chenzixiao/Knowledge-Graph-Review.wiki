## Abstract

Google's knowledge graph(KG) technology has drawn a lot of research attentions in recent years.  A knowledge graph is typically built on top of the existing databases to link all data together at web-scale combining both structured information (i.e. the list of startups attending our TNW events) or unstructured (articles like the one you are reading now).   In this article, we introduce the key techniques involved in the construction of knowledge graph. Firstly, we describe in detail the definition and architecture of the knowledge graph, and then we propose the technical framework for knowledge construction, in which the construction process is divided into three levels according to knowledge integration layer, and the knowledge processing layer, respectively. Secondly, the research status of key technologies for each level are surveyed comprehensively and investigated critically for the purpose of gradually revealing the mysteries of the knowledge graph technology, the state-of-the-art progress, and its relationship with related disciplines. Finally, five major challenges in this area are summarized, and the corresponding key research issues are highlighted.
As shows as Figure1, the process of construction is based on the original data, using a series of automatic or semi-automatic techniques to extract the knowledge elements from the original data and store them in the data layer and pattern layer of the knowledge base. It is an iterative update process, each round of iteration consists of three phases: information extraction, knowledge fusion, and knowledge processing.

##Definition and architecture of Knowledge Graph
###Definition of Knowledge Graph
KG are structured semantic knowledge bases that describe concepts and their relationships in symbolic form. Its basic unit is the "entity-relationship-entity" triple, and the entities and their related Attribute-value pairs, which are interconnected by relationships to form a network of knowledge structures.The KG represents a collection of interlinked descriptions of entities – real-world objects, events, situations or abstract concepts – where:

* Descriptions have a formal structure that allows both people and computers to process them in an efficient and unambiguous manner;
* Entity descriptions contribute to one another, forming a network, where each entity represents part of the description of the entities, related to it.
Knowledge Graphs combine characteristics of several data management paradigms. The KG can be seen as a specific type of:

* **Database**, because it can be queried via structured queries;
* **Graph**, because it can be analyzed as any other network data structure;
* **Knowledge base**, because the data in it bears formal semantics, which can be used to interpret the data and infer new facts.

Architecture of Knowledge Graph
It can be logically divided into two levels: the data layer and the pattern layer.

At the data level of the KG, knowledge is stored in the graph database in units of facts. There are two kinds of triples of "entity-relationship-entity" or "entity-property-property value" in the graph data, and all the data constitute a huge entity relationship network.

The pattern layer  is the core of the KG above the data layer. The pattern layer stores refined knowledge, usually using an ontology library to manage the pattern layer of the KG.

Construction of knowledge Graph
As shows as Figure1, the process of construction is based on the original data, using a series of automatic or semi-automatic techniques to extract the knowledge elements from the original data and store them in the data layer and pattern layer of the knowledge base. It is an iterative update process, each round of iteration consists of three phases: information extraction, knowledge fusion, and knowledge processing.

The KG has two construction methods: top-down and bottom-up. Top-down is the extraction of ontology and schema information from high-quality data sources such as Wikipedia sites,  Sina News, and added to the knowledge base. From the bottom up, the resource model is extracted from the publicly collected data, and a new mode with higher confidence is selected. After manual review, it is added to the knowledge base.

