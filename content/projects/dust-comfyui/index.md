---
date: "2026-12-11"
categories: ["AI & Tools"]
featured_image: "/img/projects/dust-comfyui/cover.webp"
title: "Dust for ComfyUI"
description: "ComfyUI nodes that run Sandflow's Dust models: images or text in, an editable 3D program and a GLB out."
background_color_class: "bg-orange"
---
**Dust for ComfyUI** brings [Dust](https://arxiv.org/abs/2612.20963), Sandflow's family of small open models that write 3D assets as code, into ComfyUI workflows.

From one to four images of an object, or a short text, Dust writes a [Sand3D](https://github.com/Sandflow-ai/sand3d) program: editable Python that builds the object. The pack then executes this program in a separate, confined process to produce a GLB.

**Features:**
- Image-to-3D and text-to-3D templates, plus an idea → local LLM → Dust template that turns a loose idea in any language into a Dust prompt
- Quantised models (2B to 9B) that run on GPUs from under 8 GB up, within 0.02 of full precision on Sandflow's benchmarks
- Sandboxed program execution with configurable timeout and memory limits
- Templates also available in API format for ComfyUI's `/prompt` endpoint

  
![](/img/projects/dust-comfyui/cover.webp "Input images and the 3D objects built by the programs Dust 9B wrote")
  

![](/img/projects/dust-comfyui/pipeline.png "From images or text to a GLB in ComfyUI")
  

[View on GitHub](https://github.com/Sandflow-ai/comfyui-dust) · [Models on Hugging Face](https://huggingface.co/Sandflow/dust-research-v1-comfyui)
