# Muse Image Composition

Use this when the user wants Muse to generate images of the same character in many different compositions, or wants to explore new angles for a character they already draw.

Source idea: @uniyume's "image generation picture book" posts, 2026-12-20. This skill restates the method in general terms; it does not copy the post's full list.

## When to use

- The user has a reference image of a character and wants the same character in a new pose, framing, or scene.
- The user wants a batch of variations to pick a favourite from, instead of one image at a time.
- The user asks for a composition number from the picture book, or asks to "try them all".

## How it works

1. Take the user's character image as the identity reference. Keep the face, hairstyle, makeup, and outfit from that image unless the user asks to change them. Do not swap in a different person from an example.
2. Pick a composition by what it changes, not by its name:
   - how close the camera is, and which part of the face or body is in frame
   - shoulder direction and where the eyes look
   - where the hands go, and what small prop they hold
   - a moment of movement, caught mid-action
   - looking through something in the foreground, such as a window, curtain, mirror, leaves, or a doorway
   - camera height and tilt, from above, below, or at an angle
   - where the empty space sits, and where the person sits in the frame
   - lines that lead the eye, such as a road, corridor, stairs, or rows of trees
   - framing and repetition, such as windows, arches, pillars, or tunnels
   - light, shadow, and reflection, including backlight, long evening shadows, and water reflections
   - contrast of scale between the person and the background
   - pose and gesture: standing, sitting, lying down, leaning, or holding something
3. For the chosen composition, borrow only the camera position, subject size, empty space, and light from the example. Keep the character and art style from the reference image.
4. Default output unless the user says otherwise: vertical 3:4, realistic, fine grain, realistic skin texture, no text, no guides, no lines or shapes overlaid on the image.
5. For a batch, generate the same character across several compositions in one run, then let the user pick favourites. For a single pick, the user only needs to say the composition they want, for example "use composition 41, the doorway gap, with my character".

## Light library

@uniyume's pinned post is a separate 75-image light picture book, in four groups. Use it as a light add-on, not as a composition:

- window light and dappled tree shadow
- sunset and seasonal light
- water and iridescent light
- small lights at night

How to use it: pick one light, add its one-line description to the user's usual prompt, or share the post link plus the character image to Muse and say "make it with this light". The same light works for realistic photos and for illustration, but the mood will differ.

Coverage, checked 2026-12-20: the main post plus its four thread posts were read image by image, 83 images in total. Each single card follows the same pattern — a light name, a light source plus how it is shown, and a short reproduction prompt in about two sentences. 74 of the 75 entries have a matching card; one entry, the dusk-blue light, has no single card in the set, so do not invent its wording. The usage card in the set says the same thing in general terms: share the post to Muse, or save a favourite card and attach it, name the light, and ask Muse to match its direction and softness while keeping the person and background as the user specifies.

## What to ask for

- If no character image is supplied, ask for one before generating. A text description alone will not keep the same character.
- If the user wants a different outfit, hairstyle, or setting, take that as an explicit change; otherwise keep the reference as it is.
- If a composition needs a specific light effect, such as a silhouette or a reflection, keep that light effect even while keeping the character unchanged.
- Write light and camera choices as hard parameters where possible: direction, angle, and relative brightness, not just "nice light".

## Illustration variant — do not mix the numbers

There is a second, separate 108-composition set by @musemenma, tried in illustration style with the same "share the post, attach a character image" method. It looks similar but its numbering and grouping are different from the original set above — for example, the same number can mean a different composition in each set.

- If the user says "illustration version" or mentions @musemenma, use that set, and say which set you are using.
- If the user gives only a number, ask which set it is from, or state the set you assumed. Do not mix numbers from the two sets in one batch.
- The illustration version works the same way otherwise: keep the character, borrow only camera, size, space, and light.

## Limits

- This skill covers composition and identity-keeping. It does not set a model, a price, or an account, and it does not guarantee that any particular image tool will accept a given prompt.
- The original post's thread contains more example images beyond the 20 in the main post, and the 75 light prompts live mainly in image cards. Add a composition to this skill only after reading its example card. Do not invent prompt text that was not read.
