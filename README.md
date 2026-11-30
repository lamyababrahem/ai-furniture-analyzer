# ai-furniture-analyzer
A multimodal AI application for furniture image understanding, structured attribute extraction, image captioning, and AI-powered image generation using Vision-Language Models.
# AI Furniture Analyzer

A multimodal AI application that uses Vision-Language Models (VLMs) to analyze furniture images, extract visual attributes, generate descriptions, and experiment with AI-powered image generation.

## Project Overview

AI Furniture Analyzer explores how multimodal AI models understand visual information and combine image and text inputs to perform furniture analysis.

Given a furniture image, the application aims to:

- Identify furniture types.
- Extract colors, materials, and styles.
- Generate natural-language image descriptions.
- Return structured JSON outputs.
- Compare different multimodal prompts.
- Evaluate model outputs for accuracy and hallucinations.
- Experiment with image generation and editing.

## Technologies

- Python
- Google Gemini API
- Vision-Language Models (VLMs)
- Pillow
- Google Colab
- JSON

## Project Structure

```text
ai-furniture-analyzer/
├── data/
│   ├── sample_images/
│   └── outputs/
├── notebooks/
├── src/
├── tests/
├── README.md
├── requirements.txt
├── .env.example
└── .gitignore
```

## Learning Objectives

This project covers:

1. Foundations of Multimodal AI.
2. Differences between LLMs and VLMs.
3. Image understanding and Visual Question Answering.
4. Image captioning and object descriptions.
5. Structured furniture attribute extraction.
6. Multimodal prompt engineering.
7. Image generation and editing.
8. Evaluation of AI-generated and extracted outputs.

## Getting Started

The initial experiments are developed using Google Colab.

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure your Gemini API key using a secure environment variable or Google Colab Secrets.

## Project Status

In development.

## Learning Resources

- [Gemini Image Understanding](https://ai.google.dev/gemini-api/docs/image-understanding)
- [Gemini Image Generation](https://ai.google.dev/gemini-api/docs/image-generation)
- [OpenAI Images and Vision](https://platform.openai.com/docs/guides/images)
