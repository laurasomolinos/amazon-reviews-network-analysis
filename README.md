# Amazon Reviews Network Analysis

This project analyses Amazon Fine Food Reviews from a social network perspective.

Computación Social y Personalización - Grado Ciencia de Datos e Inteligencia Artificial UPM (2025)

The goal is to study how users are connected through shared product consumption and to identify influential users, dense communities, and consumption patterns.

## Project Overview

The project builds a graph where users are connected based on the products they reviewed in common.

Using this network, several graph metrics were calculated to understand the structure of the community and the role of influential users.

Additionally, Natural Language Processing (NLP) techniques were applied to review data in order to extract product trends within detected communities.

## Dataset

The original dataset comes from the SNAP Stanford Amazon Fine Food Reviews dataset:

https://snap.stanford.edu/data/web-FineFoods.html

The normalized CSV used in this project is not included in the repository due to size limitations.

More information about the dataset is available in:

```text
data/README.md
```

# Main Tasks

## 1. Network Construction

A user-product network was created from Amazon review data.

Users were connected when they had reviewed products in common.

## 2. General Network Metrics

The project analysed:

Number of nodes and edges
Degree distribution
Graph density
Betweenness centrality
Transitivity
Network diameter

These metrics were used to evaluate how connected and cohesive the network was.

## 3. Influential Users Analysis

The 100 most influential users were selected based on degree centrality.

This subnetwork was analysed to understand how quickly information or product influence could spread between highly connected users.

## 4. Community Detection

Communities were detected within the graph to identify groups of users with similar purchase and review behaviour.

Examples of detected communities included:

Chips and snacks
Fruit
Candy
Cat food
Tea and coffee
Water
Dog food
Granola and cereals

##5. NLP Analysis

Text analysis was applied to reviews in order to identify relevant product trends inside the communities.

This helped interpret what types of products were most representative in each user group.

## Technologies Used
Python
Pandas
NumPy
NetworkX
Matplotlib
Jupyter Notebook
Natural Language Processing techniques

##PROJECT STRUCTURE
```text
amazon-reviews-network-analysis.
├── network_metrics_analysis.ipynb
├── poster.pdf
├── README.md
├── requirements.txt
├── .gitignore
└── data/
    └── README.md
```

## Results

The analysis showed that the network was highly connected, with dense communities and low diameter values.

The graph showed strong cohesion between users, meaning that information, recommendations, and product influence could spread efficiently across the network.

One of the most relevant communities was strongly associated with coffee-related products, showing the importance of product categories in shaping user communities.

## Poster

A summary poster of the project is included in this repository as:

poster.pdf

## Notes

This project was developed for academic purposes as part of the Data Science and Artificial Intelligence degree at Universidad Politécnica de Madrid.
