# gpt-from-scratch
GPT Language Model from Scratch | PyTorch, Python - Implemented a GPT-style Transformer with self-attention and embeddings. - Developed model training using backpropagation and AdamW. - Experimented with text generation and model optimization. - Built a FastAPI endpoint for text generation.
# GPT from Scratch (`gpt-from-scratch`)

## Overview

### What It Is
GPT from Scratch is a hands-on deep learning project focused on understanding and implementing a Generative Pre-trained Transformer (GPT)-style language model using Python and PyTorch. The project explores the internal working of Large Language Models (LLMs) by building their core components step by step without relying on pre-trained language models or high-level LLM frameworks.

### What It Does
- Processes raw text data and converts characters or tokens into numerical representations.
- Generates input and target sequences for training next-token prediction.
- Implements token embeddings and positional embeddings to represent text and sequence order.
- Uses self-attention and multi-head attention to capture relationships between tokens.
- Builds Transformer decoder blocks to process contextual information.
- Trains the language model to predict the next token based on previously available context.
- Generates new text using the trained model.

### How It Is Made
- Developed using Python and PyTorch for tensor operations and deep learning implementation.
- Uses text preprocessing and tokenization to convert raw text into training sequences.
- Implements batching and context windows to prepare training and target data.
- Builds the GPT architecture using token embeddings, positional embeddings, causal self-attention, feed-forward networks, and Transformer blocks.
- Applies forward propagation, cross-entropy loss, backpropagation, and optimization to train the model.
- Experiments with model hyperparameters such as batch size, learning rate, embedding dimensions, and context length.

## Dependencies
- `Python`
- `PyTorch`
- `NumPy`
- `Matplotlib`

## Project Objectives
- Understand the fundamentals of GPT and Transformer architecture.
- Gain practical experience in implementing neural networks from scratch.
- Explore how LLMs learn patterns and generate human-readable text.
- Develop a strong foundation in Generative AI and Large Language Models.

## Project Status
Currently under development, with approximately 35% of the implementation completed. New components, training experiments, and improvements will be added progressively.

## Expected Outcome
A working small-scale GPT-style language model capable of learning text patterns and generating new text through next-token prediction.
