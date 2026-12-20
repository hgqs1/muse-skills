# Muse Image Generation Skills

Use this when the user wants Muse to handle image work properly: reverse a prompt from a reference image, keep a brand look, shoot a product photo, design a website or mobile UI, or make a 3D explainer illustration.

Source idea: @facaishijia's post, 2026-12-19, listing eight GitHub projects. This skill restates the idea in general terms.

## The eight building blocks

1. **Guizang Material Illustration — 3D explainer illustrations**
   Turn articles, notes, complex concepts, and chart screenshots into 3D illustrations with Chinese labels. Good for knowledge and explainer images.
   http://github.com/op7418/guizang-material-illustration

2. **Product Photo Studio — product photography**
   Take a casual product photo and fix the background, light, and shadow automatically, or swap in a lifestyle scene, while keeping the product look and label as close to the original as possible.
   http://github.com/beatra-ai/ai-product-photography-skill

3. **GPT Image — professional generation and editing**
   Posters, product images, text layout, editing from a reference image, and local repainting. The repo also collects 171 prompt examples in 31 categories.
   http://github.com/wuyoscar/GPT-Image2-Skill/tree/main/skills/gpt-image

4. **Brandkit — brand visuals**
   A full brand set in one run: logo, brand mark, colours, fonts, and application mockups.
   http://github.com/Leonxlnx/imagegen-skills/tree/main/skills/brandkit

5. **Get Prompt From Image — reverse a prompt**
   Given an image the user likes, break down composition, lens, light, colour, and material, and reverse it into a prompt that can be reused.
   http://github.com/wuyoscar/GPT-Image2-Skill/tree/main/skills/get-prompt-from-image

6. **Imagegen Frontend Mobile — mobile UI**
   iOS and Android interfaces and multi-screen flows, keeping layout and colour consistent across pages.
   http://github.com/Leonxlnx/imagegen-skills/tree/main/skills/imagegen-frontend-mobile

7. **IP as Logo — mascot as logo**
   Brand mascots, with close attention to outline, colour, and proportion, aiming to stay recognisable even at 32x32 pixels.
   http://github.com/s1dashu/ip-as-logo-skill

8. **Imagegen Frontend Web — website design references**
   Website design references, generated region by region instead of cramming a whole site into one long image. Good for landing pages and product sites.
   http://github.com/Leonxlnx/imagegen-skills/tree/main/skills/imagegen-frontend-web

## How to use

1. Pick by the job, not by the list: explainer, product, poster, brand, reverse-prompt, mobile UI, mascot, or web UI.
2. Read the official docs of the chosen project first.
3. Check safety, compatibility, and cost. Prefer free options.
4. Ask the user first before anything paid or anything needing sensitive permissions.
5. After finishing, report item by item: install result, config path, and notes.

## Rules

- A bad result is often a missing skill, not a weak model. Match the skill to the job first.
- For product and brand work, keep the original look and label; do not let the model redesign them silently.
- For UI work, generate by region or by screen, not as one long image.
- For reverse-prompt work, describe what can actually be seen: composition, lens, light, colour, material. Do not invent details.
