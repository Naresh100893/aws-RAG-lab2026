# AWS RAG Lab

## Lab Goal

Build an end-to-end RAG-based DevOps/SRE assistant step by step.

The assistant will answer questions using our own data sources.

Example question:

Why is my Kubernetes pod pending?

---

## Current Data Sources

1. S3
2. GitHub

Database will be added later.

---

## Current Lab Sequence

Stage 1:
Create local project structure

Stage 2:
Build Streamlit UI

Stage 3:
Build FastAPI backend

Stage 4:
Connect Streamlit UI to FastAPI backend

Stage 5:
Add dummy backend response

Stage 6:
Add local sample document ingestion

Stage 7:
Add S3 data source

Stage 8:
Add GitHub data source

Stage 9:
Clean and chunk documents

Stage 10:
Create embeddings using external embedding provider

Stage 11:
Store embeddings in external vector database

Stage 12:
Retrieve matching chunks

Stage 13:
Send retrieved context to LLM

Stage 14:
Show final answer in Streamlit UI

Stage 15:
Dockerize the app

Stage 16:
Deploy on AWS

---

## Tools We Will Use First

Frontend:
Streamlit

Backend:
FastAPI

Language:
Python

Data Sources:
S3 and GitHub

Embeddings:
External provider for now because Bedrock quota is pending

Vector Database:
External vector DB for now

AWS:
AWS Console UI plus limited terminal commands
