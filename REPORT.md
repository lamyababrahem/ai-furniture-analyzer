# AI Furniture Analyzer — Project Report

**Author:** Lamia · **Day 6:** Vision-Language Models and Multimodal AI
**Environment:** Google Colab · **Notebook:** `notebooks/image_understanding.ipynb`

## 1. Goal

Build a small project that shows how a Vision-Language Model (VLM) can look at a furniture photo and answer questions about it. The project covers the four Day 6 exercises:

1. Give furniture images to a VLM and request descriptions.
2. Extract furniture type, color, material and style as structured JSON.
3. Compare results using different prompts.
4. Experiment with basic image generation and editing.

## 2. Background (short)

- An **LLM** reads text only. A **VLM** reads an image and text together and answers in text.
- In a VLM request, the image and the question are sent together in one message.
- **Visual Question Answering (VQA)** means asking a question about an image. **Image captioning** means asking for a description of it.

## 3. Models used

| Task | Model | Notes |
|---|---|---|
| Image understanding, descriptions, prompt comparison, VQA | `gemini-3.5-flash-lite` (Google Gemini API) | Runs on Google's servers; the API key is stored in Colab Secrets and is not in the repo. |
| Structured JSON (type, color, material, style) | `google/siglip2-base-patch16-224` (Hugging Face, open source) | Zero-shot classification: picks the best label from lists I define. |
| Image generation | `stabilityai/sd-turbo` (Hugging Face, open weights) | Research/learning license, not for commercial use. |

## 4. What I did and what I found

### Exercise 1 — Describe images with a VLM
I uploaded one photo of a wooden chair and asked Gemini for its type, color, material and style. It answered: chair, light brown, wood, rustic/traditional with vertical slats on the backrest. A second, more detailed prompt added visible features: five vertical slats, a flat wooden seat, four straight legs and a horizontal stretcher.

I also asked five visual questions (one-sentence caption, number of legs, main color, backrest features, exact wood type). The model counted 4 legs, said the main color is brown, and refused to confirm the exact wood species, listing only possible types. The model's two answers about the backrest slats were not consistent: one said five slats and another said four, which shows that counting details in an image is not fully reliable.

### Exercise 2 — Structured JSON
I used SigLIP with fixed label lists for each field. The output is always valid JSON, with values taken from my own lists:

```json
{ "type": "chair", "color": "beige", "material": "wood", "style": "scandinavian" }
```

### Exercise 3 — Compare prompts
I compared three prompts on the same image: basic, detailed and strict.

- The **detailed** prompt gave the most useful answer (type, color, material, style, features).
- The **basic** and **strict** prompts returned JSON with bounding-box or point coordinates instead of a description. The model interpreted a short or strict instruction as a detection task. This shows that prompt wording can change the kind of answer, not only its quality.

### Exercise 4 — Image generation and editing
I generated a chair from text with SD-Turbo (prompt: "a photorealistic Scandinavian oak dining chair on a white background"). The result is saved as `generated_chair.png`.

Editing was not completed. I tried image-to-image editing with SD-Turbo to turn the chair dark green, but the result stayed close to the original photo. Gemini image generation (`gemini-nano-banana-2.1`) failed with a `429 Too Many Requests` error, which means my API key has no quota for image models.

### Evaluation
I compared the SigLIP JSON with the answers I expected for this chair:

| Field | Expected | Got | Match |
|---|---|---|---|
| type | chair | chair | Yes |
| color | brown | beige | No (close neighbour) |
| material | wood | wood | Yes |
| style | classic | scandinavian | No |

**Score: 2 / 4.** Type and material were reliable. Color was a near miss, and style is subjective, so it depends on the labels I provide.

## 5. Problems and how I handled them

- A small open-source VLM (SmolVLM) was too slow on the free Colab CPU in my test, so I used the Gemini API for descriptions.
- Some Gemini model names returned errors (one not found, one too busy), so I used a model that worked.
- Gemini image generation had no quota (429), so I used an open-source model.
- Upgrading the Google library caused version conflicts with Colab, so I pinned a compatible version in `requirements.txt`.

## 6. Limitations

- The evaluation uses **one image**, so the score is only an example, not a reliable accuracy number.
- SigLIP can only choose from the labels I give it. It cannot describe anything outside the lists.
- Gemini's answers can change slightly between runs.
- AI image editing was not completed.
- SD-Turbo's license is for research and learning, and Gemini is not open source.

## 7. What I learned

- A VLM takes an image and a question together, and the wording of the question changes the answer.
- A VLM can be confident about details it cannot verify (for example the exact wood species), so a prompt that asks it to say "unknown" when unsure helps.
- Choosing from fixed labels gives clean JSON, but accuracy depends on the labels.
- Evaluation needs a known correct answer to compare against.

## 8. How to run

1. Open the notebook in Google Colab.
2. Add your Gemini key in Colab Secrets with the name `GEMINI_API_KEY` and turn on notebook access.
3. Upload a furniture image when the upload cell asks for it.
4. Run the cells in order.

Never put the API key in the notebook or the repository.
