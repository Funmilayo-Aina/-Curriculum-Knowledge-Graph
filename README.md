# Curriculum-Knowledge-Graph
A semantic knowledge graph framework for representing curriculum concepts, prerequisite relationships, and learning resources to support adaptive and explainable learning systems.


### curriculum-knowledge-graph

│

├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
│
├── docs/
│   ├── research_background.md
│   ├── system_design.md
│   ├── ontology_design.md
│   └── literature_review.md
│
├── data/
│   ├── biology_curriculum.csv
│   ├── prerequisite_edges.csv
│   ├── learning_resources.csv
│   └── ontology.ttl
│
├── notebooks/
│   ├── graph_construction.ipynb
│   ├── graph_analysis.ipynb
│   └── visualization.ipynb
│
├── src/
│   ├── build_graph.py
│   ├── ontology.py
│   ├── query_graph.py
│   ├── graph_metrics.py
│   └── visualization.py
│
├── neo4j/
│   ├── import.cypher
│   └── queries.cypher
│
├── figures/
│   ├── ontology.png
│   ├── architecture.png
│   └── sample_graph.png
│
└── experiments/
    ├── graph_statistics.md
    └── evaluation.md


## Research Motivation

Most adaptive learning systems know whether a learner answered correctly, but not how concepts relate to one another.

For example:

A student who struggles with Genetics may actually have gaps in DNA Replication, which itself depends on understanding Cell Division.

Traditional recommendation systems often miss these dependencies.

A Knowledge Graph explicitly represents these relationships so an adaptive learning system can reason about prerequisite knowledge rather than treating concepts as isolated topics.

#### Research Questions

A good repository starts with clear research questions.

For example:

RQ1

How can STEM curricula be represented as semantic knowledge graphs?

RQ2

How should prerequisite relationships be modeled for adaptive learning?

RQ3

Can graph representations improve recommendation quality compared with traditional topic lists?

RQ4

How can graph representations support explainable learning path generation?



#### Ontology Design

Define the core entities.

Classes
Course

Module

Topic

Concept

LearningResource

Assessment

LearningOutcome

Student (future extension)
Relationships
HAS_MODULE

HAS_TOPIC

HAS_CONCEPT

PREREQUISITE_OF

RELATED_TO

ASSESSED_BY

SUPPORTED_BY

LEADS_TO
Example Graph
Biology
│
├── Cell Biology
│
├── Cell Structure
│
├── Cell Membrane
│
├── Diffusion
│
└── Osmosis

Graph edges

Cell Structure
      │
      ▼
Cell Membrane
      │
      ▼
Diffusion
      │
      ▼
Osmosis

Now imagine a student fails Osmosis.

Instead of saying

Review Osmosis

the graph can infer

Review Diffusion first because it is a prerequisite.

This is the beginning of explainable reasoning.

Example Dataset
concepts.csv
id	Concept	Difficulty
C001	Cell Structure	Easy
C002	Cell Membrane	Medium
C003	Diffusion	Medium
C004	Osmosis	Hard
prerequisite_edges.csv
Source	Target
Cell Structure	Cell Membrane
Cell Membrane	Diffusion
Diffusion	Osmosis
Graph Construction
Using Python with NetworkX.

import networkx as nx

G = nx.DiGraph()

G.add_edge("Cell Structure", "Cell Membrane")
G.add_edge("Cell Membrane", "Diffusion")
G.add_edge("Diffusion", "Osmosis")

Later migrate to Neo4j.

Neo4j Representation

Example Cypher:

CREATE (:Concept {name:"Diffusion"})

CREATE (:Concept {name:"Osmosis"})

MATCH (a:Concept {name:"Diffusion"}),
      (b:Concept {name:"Osmosis"})
CREATE (a)-[:PREREQUISITE_OF]->(b)
Evaluation


Future work or  PhD Integration
Potential Future Publicationls and Directions

Publication 1 - (Curriculum Knowledge Graph) >>>>  Publication 2 - (Student Knowledge Graph) >>>> Publication 3=- (Neuro-Symbolic Reasoning) >>>> Publication 4 - 
(Explainable Adaptive Learning) >>>> Publication 5 (LLM-Based Educational Assistant)
