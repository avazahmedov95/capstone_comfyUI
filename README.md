# AI-Generated Media Cover Project

## Project Goal

Design a new cover for an iconic media piece. The goal is to create **alternative variations** of an existing well-known work, including:

* **1 book cover**
* **1 video media cover (DVD/VHS)**
* **1 audio album cover (CD/Vinyl)**

All images must be generated using a **self-hosted AI solution** (cloud or local). No public generation APIs (e.g., Sora, Replicate) are allowed.

---

## Works

### Audio album cover - Linkin Park Hybrid Theory

#### Original work

![Hybrid Theory](hybridTheory.jpg)


#### AI generated work


![ComfyUI_LinkinPark.png](ComfyUI_LinkinPark.png)


**Prompt Used:**

```
create a new original album cover for Linkin Park Hybrid Theory,
a collapsing city skyline dissolving into smoke and static,
an explosive burst of sound waves tearing through concrete,
a cracked mask falling apart, revealing chaos beneath,
echoes of anger, distortion, memory and rebellion,
urban decay, glitch, noise, shattered reality,
dark nu metal energy, raw emotion, underground atmosphere,
gritty textures, muted colors, cinematic shadows,
iconic, haunting, timeless album artwork
```

---

### Book cover - The Count of Monte Cristo

#### Original work

![The Count of Monte Cristo Book Cover.jpg](The%20Count%20of%20Monte%20Cristo%20Book%20Cover.jpg)

#### AI generated work

![ComfyUI_00147_.png](ComfyUI_00147_.png)

**Prompt Used:**

```
Create a premium book cover for "The Count of Monte Cristo".
Use a symbolic, atmospheric composition instead of a literal portrait.
Show a dramatic 19th-century scene with a prison fortress, the sea, and a distant mansion.
Include visual symbols of revenge and fate, such as broken chains, a key, a hidden treasure, or a shadowy figure in the background.
The mood should feel dark, dramatic, intelligent, and suspenseful.
Use moody lighting, deep shadows, and elegant muted colors (black, gold, deep blue).
The composition should be minimal, serious, and suitable for a classic literature book cover.
Include the title "THE COUNT OF MONTE CRISTO" clearly readable.
High-end, professional, timeless book cover style.
```

---

### Video media cover - Interstellar

#### Original work

![Interstelar.jpg](Interstelar.jpg)

#### AI generated work

![ComfyUI_Interstellar.png](ComfyUI_Interstellar.png)

**Prompt Used:**

```
Create an original cinematic sci-fi movie poster.
Do NOT copy or resemble the original Interstellar poster.
Show an astronaut in a vast space environment with distant planets and a subtle black hole in the background.
Focus on scale, atmosphere, and mystery rather than action.
Use dark cinematic lighting, realistic colors, and a clean, modern poster composition.
The mood should feel epic, emotional, and thoughtful.
Include the movie title "INTERSTELLAR" clearly readable on the poster.
High-quality, professional theatrical movie poster style.
```

---

## Workflow

### Image Generation Model Used

**Model:** FLUX.1‑Kontext‑Dev
**Version:** fp8 optimized
**File Used:** `flux1-dev-kontext_fp8_scaled.safetensors`
**Link:** [https://huggingface.co/black-forest-labs/FLUX.1-Kontext-dev](https://huggingface.co/black-forest-labs/FLUX.1-Kontext-dev)

---

### LoRAs / Extensions

* `poster-foss.safetensors` (Poster style enhancement)

---

### Technical Generation Details

| Setting    | Value        |
| ---------- |--------------|
| Sampler    | dpmpp_2m_sde |
| Scheduler  | simple       |
| Steps      | 25-30        |
| CFG        | 1.0          |
| Resolution | 768 × 1152   |
| Denoise    | 1.0          |
| Seed       | Random       |

---

### Screenshot of Pipeline / Configuration


![screenIS.png](screenIS.png)
![screenLP.png](screenLP.png)
![screenMC.png](screenMC.png)

---

## Resources Used

### Generation Platform

**Software:** ComfyUI (self‑hosted)

### Hosting Type

**Cloud:** RunPod GPU instance

### Hardware Used

| Component | Spec              |
| --------- | ----------------- |
| GPU       | NVIDIA RTX 4090   |
| VRAM      | 24GB              |
| CPU       | Cloud Instance    |
| Storage   | Persistent Volume |



