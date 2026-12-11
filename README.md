# Ngordnet

Java tool that links a WordNet semantic graph with Google NGrams word-frequency history.

## Problem

Explore how word meaning and word usage relate over time: given a word (or several), find its hyponyms and rank them by how popular they have been historically. Built as a course project for a Data Structures course at UC Berkeley.

## Workflow

```mermaid
flowchart TD
    A["Query: words, k, start year, end year"] --> B["Look up each word's synset IDs"]
    B --> C["DFS over the hyponym graph<br/>with a visited set"]
    C --> D["Hyponym set per word"]
    D --> E["Intersect the sets<br/>when there are several words"]
    E --> F{"k = 0?"}
    F -- yes --> G["Return all hyponyms, alphabetical"]
    F -- no --> H["Sum NGram counts per word<br/>over the year range"]
    H --> I["Drop words with zero count"]
    I --> J["Keep the k most frequent"]
    J --> K["Return the words, alphabetical"]
```

Data is loaded once at startup: synset lines fill a synset-ID to words map and a word to synset-IDs map, and the hyponym file fills a directed graph (parent ID to child IDs).

## Approach

- Stored WordNet as a directed graph (adjacency list from synset ID to child IDs) and resolved every reachable hyponym with a recursive DFS and a visited set.
- Handled multi-word queries with set intersection across each word's hyponyms.
- Ranked results by historical frequency to return the k most popular words in a category. When k is 0, all hyponyms are returned alphabetically.
- Wrote unit tests for cycles, self-loops, diamonds, disconnected components, and deep chains.
- Fixed a subtle bug where synset IDs split across multiple lines were overwritten instead of merged, which silently dropped hyponyms.

## Result

Hyponym lookup for single and multi-word queries, ranked by historical frequency, with graph edge cases covered by tests.

## Tools

Java.

## Code availability

This project was completed as coursework. Per course policy, solution code is not posted publicly here. I am glad to walk through the implementation directly. Reach out at vdkarthikeya@berkeley.edu.
