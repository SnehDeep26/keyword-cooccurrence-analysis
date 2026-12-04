# Keyword Co-occurrence Network Analysis

**IE6400 – Project 3**

## Introduction

The purpose of this project is to explore relationships between keywords in the scientific publications. Network analysis was used to identify important keywords and understand that how different research topics are connected.

## Network Overview

The dataset contains 66 rows, but only 49 contain keywords and contribute to the network. The analysis resulted in a network of 248 unique keywords and 2,141 edges, with a total of 2,439 keyword co-occurrences. Each node represents a keyword, and each edge represents a connection between two keywords that appear together in an article.

## Key Findings

Organizational behavior has the highest degree of 166 and the highest strength of 265. This shows that it is connected to many different keywords and frequently appears with other research topics.

Organizational effectiveness and management science also rank highly in both degree and strength.

The top ten keywords are the same for both metrics, but their rankings are slightly different. For example, corporate governance ranks tenth by degree and eighth by strength. Therefore, this shows that a keyword with fewer connections can still have a higher strength if its connections occur more frequently.

The most frequent keyword pair is organizational behavior and organizational effectiveness, which appear together in 11 articles. Organizational behavior appears in nine of the displayed top ten pairs. Five pairs share a weight of 5, so alphabetical order was used to select the final two pairs.

## Relationship Between Degree and Strength

The scatter plot shows a strong positive relationship between degree and strength, with a Pearson correlation of 0.993. About 90.8% of the edges have a weight of 1, which helps explain why these two metrics are closely related.

Most keywords have relatively low values, while organizational behavior has the highest values for both metrics.

## Conclusion

This analysis shows that organizational behavior is the most connected research topic in the given dataset. Network analysis helps identify common research themes and also relationships between topics. These findings are based on the given dataset and may not represent all scientific publications.