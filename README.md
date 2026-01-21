# Intro: Review Ranking + Grounded Summarisation

This contains a small learning-oriented Jupyter notebook to explore how
semantic ranking (using embeddings) and large language models (LLMs) can be combined
in a travel review context. This is for introductory purposes to see how this concept may be used in production environments.

## Purpose
- To learn how review ranking works using embeddings + similarity scoring
- Explore how LLMs can be used *after* ranking for grounded content generation
- Practice safe API usage and start to think about hallucination risks

## What this is
- A learning / onboarding-style prototype project 
- Simple

## What this is not!
- A production system
- Trained or fine tuned model

## How to run
1. Set an environment variable `OPENAI_API_KEY`
2. Dependencies: `pip install openai pandas numpy`
3. Open the notebook and run cells top-to-bottom
