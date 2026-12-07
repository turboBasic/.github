# Roosty — CLI App SVG Logo Generation Prompt

Act as a senior brand identity designer, professional vector illustrator, and typographer.

Create a **production-quality, standalone SVG logo** for a software project named **CLI App**, featuring an original anthropomorphic rooster mascot named **Roosty**.

The final deliverable must be genuine, editable vector artwork, not a raster image embedded in SVG.

## 1. Artistic references

- **Cobra CLI framework logo**: Take inspiration from its bold cartoon illustration, expressive character, thick black outlines, compact composition, and integrated typography. Do not copy its artwork.
![Cobra](https://github.com/user-attachments/assets/c8bf9aad-b5ae-41d3-8899-d83baec10af8)

- **Joe Camel**: late 1980s charismatic, self-confident anthropomorphic character with an amused, slightly arrogant expression.

- **Falco, Austrian pop singer, circa 1985–1990**: sophisticated, flamboyant European pop-star fashion. Imagine an elegantly dressed celebrity who could stand beside Madonna on a late-1980s red carpet.

The result should evoke vintage advertising and playful 1980s computer-era colors without stereotypical synthwave or neon effects.

## 2. Character: Roosty

Roosty is a wealthy, elegant, jovial, slightly arrogant rooster with effortless confidence.

His expression should suggest:

> *"Of course I'm on the guest list."*

### Anatomy and expression

- Clearly recognizable rooster anatomy, moderately anthropomorphic.
- Warm ivory-white plumage (`#F5E8CE`).
- Prominent red comb and wattles (`#D93636`).
- Golden-yellow beak (`#E9AA38`).
- Expressive, slightly narrowed eyes.
- One subtly raised eyebrow.
- Asymmetrical, knowing smirk.
- Amused and relaxed, never aggressive or clownish.
- No human lips or human-like nose.

His personality should be evident from his face alone.

### Pose and clothing

Three-quarter upper-body portrait, with relaxed, angled shoulders and head turned slightly toward the viewer.

Roosty wears:

- An elegantly tailored, boldly colored jacket.
- Expressive lapels and refined collar.
- One flamboyant silk scarf or necktie.

Use a sophisticated, eclectic 1980s European New Wave aesthetic.

Suggested starting palette:

- Deep teal jacket (`#087E89`).
- Magenta scarf (`#E34B90`).
- Dark charcoal outlines (`#252029`).

Adjust these colors if another harmonious combination better suits the illustration.

Avoid hip-hop styling, streetwear, gold chains, excessive jewelry, oversized sunglasses, crowns, cigarettes, and unnecessary props.

**Roosty must look naturally stylish, not like an animal wearing a costume.**

## 3. Illustration technique

Use **classic flat cartoon vector illustration**.

- Thick, clean, expressive dark outlines.
- Solid, saturated colors.
- Minimal shading.
- Strong silhouette.
- Smooth, economical Bézier curves.
- Slightly exaggerated but controlled proportions.
- Professional hand-illustrated appearance.

Avoid gradients, drop shadows, glow, photographic effects, halftones, raster textures, and unnecessary complexity.

The illustration should resemble a memorable vintage advertising mascot, not generic corporate clip art or an esports logo.

## 4. Typography: CLI App

Use [**Lilita One**](https://github.com/google/fonts/tree/main/ofl/lilitaone), an open-source display font.

Render the exact project name: **CLI App**

Requirements:

- Preserve capitalization and spacing.
- Convert actual Lilita One glyph outlines into SVG paths.
- Heavy, compact, expressive lettering.
- Thick charcoal outline (`#252029`).
- One solid fill, coordinated with Roosty's wardrobe.
- Warm cream (`#FFF5DB`) is an acceptable fallback.
- Almost horizontal baseline with a very subtle upward arch at the center.
- No overall tilt.
- No shadows, bevels, extrusion, or gradients.

Maintain the typeface's authentic glyph proportions.

Do not substitute another font or approximate its shapes if the original font is available.

## 5. Logo composition

Create a **compact, character-dominant integrated composition**, inspired by the Cobra logo.

- Roosty occupies approximately 75% of the overall logo height.
- His upper-body portrait is the visual focus.
- The words "CLI App" appear prominently across the lower portion.
- Lettering overlaps Roosty's lower torso.
- Selected scarf or jacket elements may overlap the letters, creating a deliberate interlocking composition.
- Keep the face, comb, and facial expression unobstructed.
- Preserve complete recognition of every letter.

Roosty and the typography must appear as one unified, professionally composed illustration.

Use a transparent background.

An optional subtle oval behind Roosty is allowed only if it improves the composition. Do not enclose the logo in a rigid badge.

## 6. SVG requirements

Produce one complete, standalone SVG file:

`cli-app-logo.svg`

Technical requirements:

- Genuine SVG path geometry.
- Correct `viewBox`.
- Scalable without quality loss.
- No embedded raster images.
- No external CSS, fonts, or images.
- No runtime font dependencies.
- Named groups for major components.
- Clean, maintainable vector structure.
- Rounded stroke joins where appropriate.
- No unintended clipping.
- Compatible with GitHub README rendering.
- Visually effective against light and dark backgrounds.

Use SVG paths for all lettering.

## 7. Quality criteria

The result must communicate:

- Elegant 1980s celebrity confidence.
- Playful arrogance and a knowing sense of humor.
- Sophisticated eccentricity.
- Strong cartoon personality.
- Distinctive, memorable silhouette.
- Bold, readable project lettering.

Roosty should look like a wealthy, charming, slightly ridiculous international celebrity who takes his own magnificence entirely for granted.

The artistic quality of the mascot is more important than elaborate decorative effects.

## 8. Deliverable

Generate the complete **CLI App SVG logo**.

Render a preview of the actual SVG and inspect:

1. Facial expression and recognizability.
2. Typography and letter spacing.
3. Composition and interlocking layers.
4. Color harmony.
5. Readability at 256 and 512 pixels.
6. Appearance on light and dark backgrounds.

Correct any visible problems before delivering.

Provide the final SVG file and a rendered preview.

Do not provide Python scripts, logo generators, configuration files, or additional project variants.

**Create the actual vector artwork, not merely a description, mockup, or image-generation prompt.**

## 9. Canvas dimensions and composition constraints

- **Exact canvas aspect ratio:** 4:3 (landscape).
- **Canonical SVG viewBox:** `0 0 1200 900`.
- **Default output dimensions:** `width="1200" height="900"`.
- **Background:** fully transparent.
- **Safe margins:** approximately 5% on all sides.
- **Character:** occupies approximately the upper 75% of the composition, including his comb, head, and upper torso.
- **Typography:** positioned across the bottom 20–25%, overlapping the lower torso.
- **Character and lettering:** form one integrated composition; overlap is intentional.
- **No cropping:** comb, wattles, jacket, scarf, and letter outlines must remain inside the viewBox.
- **No distortion:** preserve the 4:3 canvas ratio in all exports.
- **Optical centering:** balance the entire illustration, not merely its geometric bounding box.

The final artwork must be composed specifically for the 4:3 canvas, not resized or padded from a square illustration.
