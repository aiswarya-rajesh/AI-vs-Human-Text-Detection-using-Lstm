# AI-vs-Human-Text-Detection-using-Lstm
Social Network Analysis of Disaster Information Spread During the Kerala Floods using Twitter data. This project analyzes Twitter-based disaster communication using Social Network Analysis (SNA) techniques to identify influential users, community structures, and information dissemination patterns during the Kerala floods.
# Social Network Analysis of Disaster Information Spread During the Kerala Floods

This repository contains the implementation and analysis of a **Social Network Analysis (SNA)** study conducted on Twitter interaction data related to the **Kerala floods**. The project aims to understand how disaster-related information spreads on Twitter, identify influential users, and analyze the structural properties of the communication network during emergency situations.

---

## 📌 Project Overview

During natural disasters, social media platforms such as Twitter play a crucial role in disseminating real-time information. This project models Twitter interactions (retweets, mentions, and replies) as a **directed social network** and applies standard SNA metrics to examine:

- Information dissemination patterns
- Influence of users
- Network fragmentation and connectivity
- Community and core–periphery structure

---

## 🎯 Objectives

- To model Twitter disaster communication as a directed graph
- To identify influential and bridging users
- To analyze network-level properties such as density and reciprocity
- To detect communities and core users involved in disaster communication
- To derive insights useful for improving emergency information dissemination

---

## 🗂 Dataset Description

- **Nodes**: Twitter users involved in Kerala flood-related discussions  
- **Edges**: Directed interactions representing retweets, mentions, or replies  
- **Format**: GraphML  
- **Network Size**:
  - Nodes: 697
  - Edges: 362

---

## 🛠 Tools and Technologies Used

- **Python 3**
- **NetworkX** – network construction and analysis
- **Pandas** – data handling and tabulation
- **SocNetV (Social Network Visualizer)** – network visualization
- **GraphML** – network data format

---

## 📊 Analysis Performed

The following Social Network Analysis measures were computed:

### Network-Level Measures
- Network density
- Reciprocity
- Weakly connected components
- Largest connected component size

### Node-Level Measures
- Degree centrality (in-degree and out-degree)
- PageRank
- Betweenness centrality
- Closeness centrality
- k-core analysis

### Structural Measures
- Community detection (Louvain method)
- Degree assortativity
- Core–periphery structure

### Visualization
- Fruchterman–Reingold force-directed layout to reveal clusters, central users, and peripheral nodes

---

## 🔍 Key Findings

- The network is **extremely sparse** (density = 0.000746) and **broadcast-oriented**
- Communication is largely **one-way** (reciprocity = 0)
- The network is **highly fragmented** with 346 weakly connected components
- A small number of users dominate information dissemination
- The core–periphery structure is weak (maximum k-core = 2)
- Communities are mostly small and localized
- Influential users primarily broadcast information to less-connected users

---

## 📁 Repository Structure


