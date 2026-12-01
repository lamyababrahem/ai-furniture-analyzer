# AI Furniture Analyzer

A small multimodal AI project that uses Vision-Language Models (VLMs) to analyze furniture images: describe them, extract type, color, material and style as JSON, compare prompts, evaluate the results, and generate an image.

Full write-up: see [REPORT.md](REPORT.md).

## What it does

1. Describes a furniture image and answers visual questions about it (Gemini).
2. Extracts type, color, material and style as JSON (SigLIP, open source).
3. Compares three prompts on the same image.
4. Evaluates the extracted JSON against expected values.
5. Generates a furniture image from text (SD-Turbo, open weights).

## Models

| Task | Model |
|---|---|
| Descriptions, VQA, prompt comparison | `gemini-3.5-flash-lite` (Google Gemini API) |
| Structured JSON | `google/siglip2-base-patch16-224` (Hugging Face) |
| Image generation | `stabilityai/sd-turbo` (Hugging Face, research/learning license) |

## Project structure

```
ai-furniture-analyzer/
├── data/
│   ├── sample_images/
│   └── outputs/          # furniture_analysis.json, prompt_comparison.json, generated_chair.png
├── notebooks/
│   └── image_understanding.ipynb
├── src/
├── tests/
├── REPORT.md
├── README.md
├── requirements.txt
├── .env.example
└── .gitignore
```

## Getting started (Google Colab)

1. Open `notebooks/image_understanding.ipynb` in Google Colab.
2. Create a Gemini API key in Google AI Studio.
3. In Colab, open the Secrets panel (key icon), add a secret named `GEMINI_API_KEY`, and turn on notebook access.
4. Run the cells in order and upload a furniture image when asked.

Never commit your API key to this repository.

## Results (one example chair)

- JSON from SigLIP: `{"type": "chair", "color": "beige", "material": "wood", "style": "scandinavian"}`
- Evaluation score: 2 / 4 (type and material correct; color and style differ from my expected answers).
- The detailed prompt gave the best description. The basic and strict prompts returned coordinates instead of text.

## Limitations

- Evaluated on one image only.
- SigLIP can only choose from the labels provided.
- Gemini image generation had no quota on my key (429), and AI image editing was not completed.
- Gemini is not open source, and SD-Turbo is not licensed for commercial use.

## Project status

Day 6 exercises completed except image editing. Next steps: more test images, better label lists and a working image-editing example.

## Learning resources

- Gemini API: Image understanding and image generation documentation
- OpenAI: Images and Vision guide
