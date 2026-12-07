# Efficient Query Routing for Retrieval
We investigate how a query router affects retrieval score and latency compared to always on alternatives.
- Riccardo Baljak 
- João Vitor de Araújo Trindade
- Andrew William Howell

## Abstract

Inspired by Abdallah et al. [1], who show that LLM-based retrievers are costly and their retrieval scores are inconsistent, we investigate how a query router affects retrieval score and latency compared to always-on alternatives.

We initially use a fast retriever (BM25) for all queries, and then use a predictor (e.g., logistic regression) to estimate how reliable the results are. The router then either keeps the BM25 results or routes the query to one of two neural retrievers, depending on the task's necessity: a cheaper one, SBERT [2] (`all-mpnet-base-v2`), or a more expensive one, DIVER [3] (`DIVER-4B`).

We test our router against always-BM25, always-cheap, always-expensive, random, and an oracle router that always picks the ideal retriever, comparing the retrieval effectiveness and response time of each approach. We use nDCG@10 and response time as metrics. Experiments use FiQA-2018 from BEIR [4], which has separate train, dev and test queries, with BRIGHT as an optional extra test set.

## Overview

![Efficient Query Routing for Retrieval](images/query-routing.png)

## References

1. Abdallah et al. (2026). *LLM-based retrievers* (`abdallah2026llmretrievers`).
2. Reimers, N. and Gurevych, I. (2019). *Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks*. EMNLP.
3. DIVER (`DIVER`).
4. Thakur, N. et al. (2021). *BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models*. NeurIPS Datasets and Benchmarks.
