# Efficient Query Routing for Retrieval
We investigate how a query router affects retrieval score and latency compared to always on alternatives.
- Riccardo Baljak 
- João Vitor de Araújo Trindade
- Andrew William Howell

## Abstract 
Inspired by Abdallah et al.~\cite{abdallah2026llmretrievers}, who shows that LLM-based retrievers are costly and their retrieval scores are inconsistent, we investigate how a query router affects retrieval score and latency compared to always on alternatives. 
We would initially use a fast retriever (BM25) for all the queries, and then use a predictor(e.g., logistic regression) to estimate how reliable the results are. Then the router would either keep the BM25 results, or route the query between two neural retriever options, one cheaper SBERT \cite{reimers-2019-sentence-bert} (all-mpnet-base-v2) and one more expensive  DIVER \cite{DIVER} (DIVER-4B), depending on the task’s necessity.  
We will test our router against going always-BM25, always-cheap, always-expensive, random and also against a router that picks always the ideal retriever, comparing the retrieval effectiveness and response time of each approach. We use nDCG@10 and response time to measure each approach. Experiments use FiQA-2018 from BEIR~\cite{thakur2021beir}, which has separate train, dev and test queries, with BRIGHT as an optional extra test set. 

## Overview

![Efficient Query Routing for Retrieval](images/query-routing.png)
