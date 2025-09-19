# 🌌 Text-Based Image Enhancement and Super-Resolution Using Diffusion Models

*Enhance and upscale images using diffusion models guided by natural language descriptions.*

---

## 📖 Overview
This project provides a solution for **text-guided image enhancement** and **super-resolution** using state-of-the-art diffusion models.  
It enables:
- Improving and upscaling images based on natural language instructions.
- Producing **high-resolution outputs** consistent with textual descriptions.
- Introducing new details guided by prompts, beyond traditional pixel-based super-resolution.

The system leverages **DeepFloyd IF** (via 🤗 *Diffusers*), with a **T5-XXL text encoder** and a **UNet denoiser**, to refine and upscale images in multiple stages.

---

## ✨ Features
- 📝 **Text-Guided Enhancement** – Improve existing images with descriptive prompts.  
- 🔍 **Diffusion-Based Super-Resolution** – Upscale images (e.g., 64×64 → 256×256 or higher).  
- 🖼️ **Two Modes** – Generate images *from scratch* or enhance *given inputs*.  
- ⚡ **Optimized Performance** – FP16 precision, GPU offloading for efficiency.  
- 🔧 **Extensible** – Adaptable for editing, inpainting, or domain-specific fine-tuning.  

---

## ⚙️ Installation

### Requirements
- Python **3.9+**  
- PyTorch **2.x** with CUDA support  
- NVIDIA GPU (**8GB+ VRAM recommended**)  
- Works on **Linux/Windows**  

### Setup
1. **Clone the repository**
   ```bash
   git clone https://github.com/manishgosala/Text_Based_Image_Enhancement_and_Super_Resolution_using_Diffusion_Models.git
   cd Text_Based_Image_Enhancement_and_Super_Resolution_using_Diffusion_Models
   ```

2. **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```
 -This installs Hugging Face libraries (diffusers, transformers, etc.).
⚠️ Ensure PyTorch is installed separately from pytorch.org
 with the correct CUDA version.

3. **Download models**
 -On first run, model weights (e.g., DeepFloyd IF-I-XL) will download automatically from Hugging Face Hub.
 -Make sure you have accepted the license and configured your token:
    ```bash
    huggingface-cli login
    ```
    or
    ```bash
    export HUGGING_FACE_HUB_TOKEN=your_token_here
    ```
4. **(Optional) GPU Setup**
 -Install NVIDIA CUDA drivers.
 -CUDA 11+ with the corresponding PyTorch build recommended.

 ## 🚀 Usage
1. **Super-Resolution with a Prompt**
    ```bash
    python enhance.py --input path/to/low_res.png \
                  --prompt "a high-quality photo of an old monument with sharp details" \
                  --output path/to/output.png \
                  --steps 50
    ```
2. **Generate an Image from Text**
    ```bash
    python enhance.py --prompt "a watercolor painting of a sunset over the mountains" \
                  --output output_image.png \
                  --steps 50
    ```

---

 ## 📊 Evaluation on Dataset
 Download **Multimodal CelebA-HQ** dataset to:  
 `/data/work_data/multi_mod_celebahq`
 
🔹 16× SR with DDNM + Classifier-Free Guidance
    ```bash
    python run_dataset_imagen_superresolution.py --count 200 --scale 16 -g1 7 -g2 4 --run 3 --algo ddnm
    ```
🔹 16× SR with DPS + Classifier-Free Guidance
    ```bash
    python run_dataset_imagen_superresolution.py --count 200 --scale 16 -g1 7 -g2 4 --algo dps --dps_scale 0.5 --dec_steps 250 --sr_steps 100 --start_time 100 --run 1
    ```
🔹 16× SR with PiGDM + Classifier-Free Guidance
    ```bash
    python run_dataset_imagen_superresolution.py --count 200 --scale 16 -g1 7 -g2 4 --algo pigdm --dps_scale 0.5 --dec_steps 250 --sr_steps 100 --start_time 100 --run 1
    ```
👉 Notes:
 -Use -g1 1 and -g2 1 to disable classifier-free guidance.
 -Set --scale 16 for 16× super-resolution.
 -Adjust --dec_steps and --sr_steps for diffusion step control.

---

 ## 📂 Project Structure

```
├── _pycache__/                          # Cache files
├── demo-checkpoint_2.ipynb              # Example demo notebook
├── input_female_reference.png           # Sample input
├── input_male_reference.jpg             # Sample input
├── LRx4.png / LRx16.png                 # Sample low-res images
├── pipeline_if.py                       # Base diffusion pipeline
├── pipeline_if_superresolution.py       # Super-resolution pipeline
├── requirements.txt                     # Python dependencies
├── run_dataset_imagen_ddnm.py           # Dataset eval script (DDNM)
├── run_dataset_imagen_superresolution.py# Dataset eval script (SR)
├── textguidedsr.png                     # Logo / reference image
├── TextGuidedSR_FemaleVersion.ipynb     # Notebook version
├── TextGuidedSR_MaleVersion.ipynb       # Notebook version
├── utils.py                             # Helper functions

   
```
---

## 📜 License

This project is licensed under the MIT License – free to use, modify, and distribute.

---

## 🙌 Acknowledgements
 - 🤗 Hugging Face Diffusers
 - 🖼️ DeepFloyd IF
 - 📊 CelebA-HQ Dataset



