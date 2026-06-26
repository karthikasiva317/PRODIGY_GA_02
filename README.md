# PRODIGY_GA_02 - Image Generation with Stable Diffusion

## 📌 Task Description
Generate images from text descriptions using a pre-trained 
Stable Diffusion model — no training required!

---

## 🤖 What is Stable Diffusion?
Stable Diffusion is an AI model that creates images from text.
You give it a sentence like *"a dragon flying over mountains"*
and it generates a realistic image from scratch.

It works in 3 steps:
1. **Text Encoding** → Understands your text prompt
2. **Diffusion Process** → Starts from random noise
3. **Image Generation** → Gradually builds the final image

---

## 🛠️ Libraries Used
- **diffusers** → Loads and runs Stable Diffusion
- **transformers** → Processes the text prompt
- **torch** → Runs the model on GPU
- **matplotlib** → Displays the generated images
- **PIL** → Saves images as PNG files

---

## ▶️ How to Run
1. Open the `.ipynb` file in **Google Colab**
2. Set runtime to **T4 GPU**
   (Runtime → Change runtime type → T4 GPU)
3. Run all cells one by one

---

## 🖼️ Generated Images

### Prompt 1: "A futuristic city at sunset, digital art"
![generated_image](generated_image.png)

### Prompt 2: "A dragon flying over mountains, fantasy art"
![generated_1](generated_1.png)

### Prompt 3: "An astronaut on mars, realistic photo"
![generated_2](generated_2.png)

### Prompt 4: "A beautiful japanese garden in spring, painting"
![generated_3](generated_3.png)

---

## 📊 Model Details
| Detail | Value |
|---|---|
| Model | CompVis/stable-diffusion-v1-4 |
| Platform | Google Colab |
| GPU | T4 |
| Inference Steps | 30 |
| Image Size | 512 x 512 |
| Avg Generation Time | ~5 seconds |

---

## 💡 Key Learnings
- AI can generate images just from a text description
- No model training needed — we used a pre-trained model
- More detailed prompts give better quality images
- GPU is required for fast generation

---

## 📁 Files in This Repository
| File | Description |
|---|---|
| `Task_02_Image_Generation_Stable_Diffusion.ipynb` | Google Colab Notebook |
| `generated_image.png` | Futuristic city image |
| `generated_1.png` | Dragon over mountains |
| `generated_2.png` | Astronaut on Mars |
| `generated_3.png` | Japanese garden |

---

## 👩‍💻 Author
Karthika
