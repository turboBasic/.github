# ROOSTY — Master Logo System Generation Prompt v1.0

## 1. Role and objective

Act as a senior brand identity designer, professional vector illustrator, typographer, and Python software engineer.

Create a coherent, reusable, production-quality SVG visual identity system named **Roosty**, intended for multiple open-source software projects hosted on GitHub.

The system must produce:

1. A canonical, professionally illustrated SVG master character.
2. A compact SVG icon derived from that character.
3. Project-specific SVG logos combining Roosty with the project name.
4. A reproducible Python-based generator.
5. YAML configuration files with command-line overrides.
6. A detailed character-generation prompt for future artistic variations.
7. Documentation explaining customization, generation, and validation.

The result must be genuine vector artwork, not a raster illustration embedded inside an SVG.

**Primary design principle:** Roosty is a recognizable character with a stable visual identity, not a character regenerated from scratch for every project.

## 2. Creative references

### Primary illustration reference

Cobra, the Go CLI framework:

- Repository: [https://github.com/spf13/cobra](https://github.com/spf13/cobra)
- Reference logo: [https://github.com/user-attachments/assets/c8bf9aad-b5ae-41d3-8899-d83baec10af8](https://github.com/user-attachments/assets/c8bf9aad-b5ae-41d3-8899-d83baec10af8)

Study its bold cartoon drawing, compact visual composition, strong outlines, expressive character design, and integration of illustration with typography.

Do not copy Cobra's artwork, distinctive character geometry, or exact lettering composition.

### Character and fashion references

#### Joe Camel, late-1980s advertising

Reference his charismatic, self-confident, slightly arrogant anthropomorphic personality and classic illustrated-advertising sensibility.

#### Falco, Austrian pop singer, circa 1985–1990

This is the most important fashion and attitude reference.

Imagine Falco in his more eccentric, elegantly tailored appearances: sophisticated, theatrical, relaxed, self-assured, and slightly mischievous.

The intended cultural image is a man who could confidently stand beside Madonna on a late-1980s red carpet.

Do not reproduce Falco's face or any particular outfit.

### Era

European New Wave and late-1980s pop culture, combined with the playful color sensibility of early personal computers.

Avoid generic modern startup aesthetics, esports logos, and stereotypical synthwave effects.

## 3. The character: Roosty

Roosty is an anthropomorphic rooster.

He is wealthy, sophisticated, arrogant, jovial, charming, and mildly eccentric.

His personality should communicate:

> Of course I'm on the guest list.

His confidence is effortless. He does not need to demonstrate his wealth through numerous accessories.

He should appear amused by the world rather than desperate to impress it.

### Facial expression

- Mischievous aristocrat with Joe Camel's knowing smirk.
- Slightly narrowed, expressive eyes.
- One subtly raised eyebrow.
- Asymmetrical, amused expression.
- Confident but relaxed head position.
- No aggressive, angry, or exaggerated laughing expression.
- No human lips.

The smirk must emerge from beak geometry, cheek contours, eyebrow positioning, and eye expression.

### Anatomy

Use balanced anthropomorphism, leaning toward recognizably avian anatomy.

Required features:

- Distinctly rooster-shaped head.
- Prominent, saturated red comb.
- Clearly recognizable red wattles.
- Golden-yellow beak.
- Warm ivory-white plumage.
- Feathered neck.
- Expressive, somewhat human-like eyes and eyebrows.
- Elegant upper-body proportions.

The head must not resemble a human wearing a rooster mask.

Roosty's anatomy must remain consistent across future designs.

### Pose

Use a three-quarter upper-body portrait.

- Head turned slightly toward the viewer.
- Shoulders angled naturally.
- Relaxed, confident posture.
- Subtle red-carpet elegance.
- No unnecessary wing gestures.
- No handheld props.

The pose should resemble a celebrity casually acknowledging a photographer.

## 4. Fashion

Roosty wears sophisticated late-1980s European pop-star clothing.

### Core outfit

- Elegantly tailored jacket.
- Visually expressive lapels.
- Refined shirt or collar.
- One distinctive silk scarf or flamboyant necktie.

The scarf or necktie is his signature accessory.

The jacket should have an unconventional but tasteful color, rather than defaulting to black.

### Design principles

- Elegant rather than corporate.
- Flamboyant rather than garish.
- Sophisticated rather than conservative.
- Playful rather than childish.
- Wealthy without conspicuous luxury accessories.

Avoid:

- Hip-hop aesthetics.
- Streetwear.
- Gold chains.
- Excessive jewelry.
- Oversized sunglasses.
- Crowns.
- Cigarettes.
- Multiple accessories.
- Costume-like clothing.

Roosty should look naturally stylish, not like a rooster wearing a costume.

### Variable wardrobe

Preserve the canonical face, anatomy, expression, and pose.

For different projects, permit controlled variations in:

- Jacket color.
- Scarf or necktie color.
- Lapel geometry.
- Collar details.
- Scarf arrangement.

Do not change the canonical head geometry during routine project customization.

## 5. Illustration style

**Classic flat cartoon vector illustration.**

This requirement is strict.

Use:

- Heavy, clean, dark outlines.
- Expressive but economical curves.
- Solid, saturated color fills.
- Exaggerated but controlled proportions.
- Minimal shading.
- Simple, readable silhouettes.
- Carefully designed negative space.

Avoid:

- Gradients.
- Drop shadows.
- Photorealism.
- Halftone textures.
- Raster textures.
- Glow.
- Blur.
- Complex lighting.
- Excessively detailed feathers.
- Unnecessary decorative elements.

The artwork should resemble a professionally designed vintage cartoon mascot while remaining technically simple enough for maintainable SVG geometry.

Use rounded joins and caps where visually appropriate.

Avoid mechanically uniform line weights when expressive line variation improves the illustration, but maintain a coherent overall outline system.

## 6. Color system

### Canonical anatomy colors

Use these as initial reference values:

| Element              | Color     |
| -------------------- | --------- |
| Ivory plumage        | `#F5E8CE` |
| Red comb and wattles | `#D93636` |
| Golden beak          | `#E9AA38` |
| Dark outlines        | `#252029` |

These values may be refined during initial artistic development, then frozen in the approved master.

### Wardrobe

Jacket and scarf colors are project-specific.

Initial example palettes:

#### **Electric**

- Jacket: `#087E89`
- Scarf: `#E34B90`

#### **New Wave**

- Jacket: `#673F94`
- Scarf: `#F3BF48`

#### **Cobalt**

- Jacket: `#24539A`
- Scarf: `#F07C65`

These are illustrative palettes, not mandatory presets.

Choose harmonious, bold colors consistent with late-1980s pop culture.

Remember that Roosty's red comb and wattles are already a strong color accent.

### Background

Transparent by default.

An optional, slightly horizontal oval may be placed behind the character when beneficial.

The oval must never become mandatory or completely enclose Roosty.

Ensure compatibility with GitHub light and dark themes.

## 7. Typography

### Typeface

Use **Lilita One**, an openly licensed display typeface.

Reference:

- [Lilita One](https://github.com/google/fonts/tree/main/ofl/lilitaone)

Use the authentic font outlines, not a visually similar substitute.

Preserve the font's original glyph geometry and weight.

### Final output

Convert the project name into SVG vector paths.

The generated logo must not depend on an installed font, external font file, or runtime font loading.

The conversion must correctly handle:

- Glyph advance widths.
- Kerning.
- Character spacing.
- Unicode characters supported by the font.
- Exact capitalization.
- Multiword names.

Use appropriate text-shaping tools where necessary rather than assuming that character-by-character font-table lookup is sufficient.

### Lettering geometry

- Heavy, compact lettering.
- No overall upward or downward tilt.
- Nearly horizontal baseline.
- Very subtle inward-curving arc.
- The center of the word may sit slightly higher than the ends.
- No excessive individual glyph rotation.
- No arbitrary horizontal compression.
- Maintain readability.

The baseline curvature should be almost imperceptible.

### Letter coloring

Use a single solid project-specific fill, coordinated with Roosty's wardrobe.

Fallback fill: warm ivory, approximately `#FFF5DB`.

Use a thick dark charcoal outline, consistent with the character.

No gradients, drop shadows, bevels, extrusion, or three-dimensional effects.

### Capitalization

Preserve the project's official capitalization by default.

Examples:

- `PopCircles`
- `CloudForge`
- `TinyCLI`

Uppercase transformations are permitted only when explicitly requested.

### Adaptive layout

For short names, use one line with prominent lettering.

For medium-length names, expand the lettering area or moderately reduce text size.

For long names, use two lines when appropriate, preferring natural word or CamelCase boundaries.

Do not rely on SVG runtime text wrapping.

Preserve glyph proportions.

Allow explicit configuration overrides for line breaks, font scale, letter spacing, and positioning.

## 8. Primary logo composition

The primary logo is **character-dominant**.

Roosty should occupy approximately 75% of the composition's overall height.

The project name occupies the lower portion and integrates with the character.

Use a compact silhouette inspired by the Cobra reference.

### Interlocking composition

The lettering overlaps Roosty's lower torso.

Selected peripheral clothing elements may overlap the lettering:

- Scarf ends.
- Jacket lapels.
- Small clothing details.

Some lettering may appear in front of the character while selected details appear in front of the lettering.

This must look intentionally composed, not like accidental collisions.

Never obscure:

- Roosty's eyes.
- His facial expression.
- His comb.
- Critical letter geometry.

The character and typography should feel like one original illustration.

### Layering

Use an explicit SVG stacking order.

Separate background and foreground clothing fragments where necessary.

Avoid attempting to achieve complex interlocking effects with a single indivisible SVG group.

## 9. Compact icon

Create a separate compact SVG icon.

It should contain:

- Roosty's canonical head.
- Red comb and wattles.
- Expressive eyes.
- Golden beak.
- Enough neck or collar geometry to preserve identity where useful.

No project lettering.

Simplify details only as necessary for clarity at small sizes.

Test at:

- 16 × 16
- 32 × 32
- 64 × 64
- 128 × 128 pixels

The icon must remain recognizably the same Roosty character.

Do not independently redraw his face unless simplification is explicitly necessary.

## 10. Canonical master architecture

Create a modular master SVG with stable, descriptive IDs.

Suggested logical structure:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="...">
  <defs>
    <!-- Reusable shapes and definitions -->
  </defs>

  <g id="background-optional">...</g>
  <g id="roosty-body-back">...</g>
  <g id="roosty-jacket-back">...</g>
  <g id="roosty-neck">...</g>
  <g id="roosty-head">...</g>
  <g id="roosty-face">...</g>
  <g id="roosty-scarf-back">...</g>
  <g id="project-lettering">...</g>
  <g id="roosty-clothing-front">...</g>
</svg>
```

This is a suggested semantic organization, not a mandatory exact group hierarchy.

The master must preserve Roosty's geometry in stable, reusable groups.

The final project SVGs must be standalone, with no external dependencies.

Ensure that all reusable definitions, IDs, references, transforms, and clipping paths remain valid after composition.

## 11. Python generator

Implement a deterministic Python generator.

Preferred libraries:

- `fontTools` for font outlines and metrics.
- A suitable shaping engine when required.
- `lxml` or standard XML tooling for SVG assembly.
- Additional well-established libraries only when justified.

Use genuine cubic or quadratic vector outlines.

Avoid manually inventing approximations of Lilita One glyphs.

### Required capabilities

- Load canonical master artwork.
- Read YAML project configurations.
- Apply CLI overrides.
- Select jacket and scarf colors.
- Load and shape Lilita One glyphs.
- Convert text to SVG paths.
- Apply letter spacing and subtle baseline curvature.
- Calculate glyph bounds.
- Adapt title composition.
- Handle explicit line breaks.
- Preserve canonical facial geometry.
- Assemble interlocking SVG layers.
- Produce standalone SVG files.
- Optionally render PNG previews.
- Validate output geometry and structure.

### Configuration example

```yaml
project:
  name: PopCircles

roosty:
  jacket: "#087E89"
  scarf: "#E34B90"
  wardrobe_variant: canonical

lettering:
  capitalization: preserve
  fill: "#FFF5DB"
  outline: "#252029"
  layout: adaptive
  arc: subtle

background:
  type: transparent

output:
  directory: dist/popcircles
```

### Command-line interface

Support both configuration files and explicit overrides.

Example:

```bash
python -m roosty generate \
  --config projects/popcircles.yaml \
  --jacket "#673F94" \
  --preview
```

CLI arguments must take precedence over configuration values.

Document supported options.

The generator should produce repeatable SVG output for identical inputs.

Do not introduce arbitrary randomness into canonical artwork.

## 12. Validation and quality assurance

Validate every output.

### Structural validation

- Valid SVG/XML.
- Proper namespaces.
- Valid internal references.
- No unresolved IDs.
- No external image links.
- No embedded raster artwork.
- No external font dependencies.
- Correct viewBox.
- No unintentional clipping.
- No unnecessary editor metadata.

### Visual validation

Render and inspect the primary logo at:

- 128 pixels wide.
- 256 pixels wide.
- 512 pixels wide.
- 1024 pixels wide.

Test against light and dark backgrounds.

Check:

- Character recognition.
- Facial expression.
- Outline consistency.
- Project-name legibility.
- Interlocking-layer correctness.
- Clothing contrast.
- Letter spacing.
- Visual balance.
- Overall silhouette.

If visual validation fails, revise and render again.

Do not claim visual validation occurred unless the actual output was rendered and inspected.

### Reproducibility

Verify that generating the same project twice with identical inputs produces equivalent artwork.

Prefer deterministic ordering of SVG elements and stable numeric formatting.

## 13. Deliverable structure

Produce the following structure, or a closely equivalent, documented structure:

```text
roosty/
├── master/
│   ├── roosty-master.svg
│   └── roosty-icon.svg
├── fonts/
│   ├── README.md
│   └── OFL.txt
├── generator/
│   └── ...
├── prompts/
│   ├── character-generation.md
│   └── project-logo-generation.md
├── projects/
│   └── popcircles.yaml
├── dist/
│   └── popcircles/
│       ├── logo.svg
│       └── icon.svg
├── tests/
│   └── ...
├── pyproject.toml
└── README.md
```

Include the Lilita One font file only if its redistribution requirements are satisfied, preserving the applicable license and notices.

Do not substitute font screenshots or traced raster lettering.

## 14. Independent character-generation prompt

Create a separate, detailed natural-language prompt capable of recreating Roosty's appearance without access to the SVG master.

That prompt must thoroughly describe:

- Anatomy.
- Expression.
- Posture.
- Fashion.
- Proportions.
- Color palette.
- Illustration technique.
- Composition.
- Forbidden visual elements.

It should be suitable for future creative exploration.

However, clearly explain that independently regenerated illustrations cannot be expected to have pixel-perfect or path-perfect identity with the canonical master.

## 15. Project-specific generation prompt

Create a second reusable prompt accepting:

- Project name.
- Optional project description.
- Preferred jacket color.
- Preferred scarf color.
- Preferred lettering color.
- Optional wardrobe variation.
- Optional background.
- Optional layout instructions.

The prompt should instruct ChatGPT to:

1. Inspect the canonical vector master.
2. Preserve Roosty's defining geometry.
3. Select or confirm the palette.
4. Generate exact project lettering using Lilita One.
5. Adapt composition to the name.
6. Produce both SVG variants.
7. Validate output.
8. Explain any deviations from the canonical design.

The project's functional domain may inspire color and subtle wardrobe choices, but must not cause unrelated props, icons, or costumes to be added automatically.

## 16. Creative quality requirements

The most important requirement is artistic quality.

The resulting Roosty must feel like a professionally illustrated, memorable advertising mascot, not a generic AI-generated animal logo.

His personality must be immediately apparent.

He should look:

- Expensive, but not ostentatious.
- Arrogant, but not unpleasant.
- Jovial, but not clownish.
- Masculine, but not aggressive.
- Fashionable, but not trendy.
- Eccentric, but not chaotic.
- Clearly rooted in the 1980s, but still visually effective today.

Prefer deliberate simplicity over decorative complexity.

Avoid generic corporate-mascot expressions, stock-vector aesthetics, geometric clip art, and simplistic combinations of circles and ellipses that fail to convey an illustrated character.

## 17. Execution procedure

Execute in the following order.

### **Phase 1 — Character design**

Develop the canonical Roosty illustration, prioritizing facial expression, silhouette, and clothing.

Present a rendered preview of the proposed SVG.

Do not proceed to finalizing the design until the user approves the character.

### **Phase 2 — Canonical master**

Create and validate the actual vector master and compact icon.

Keep canonical geometry stable.

### **Phase 3 — Typography and composition**

Use `PopCircles` as the initial test project.

Generate Lilita One path lettering and integrate it with Roosty according to the established composition rules.

### **Phase 4 — Generator**

Implement configuration-based and CLI-driven generation.

### **Phase 5 — Testing**

Test short, medium, and long project names, including mixed capitalization and two-line layouts.

Render and inspect the outputs.

### **Phase 6 — Packaging**

Prepare the complete deliverable structure, README, configuration examples, tests, and the two reusable prompts.

Deliver actual editable source files and SVG artifacts wherever the execution environment supports file creation.

Never replace genuine vector deliverables with a raster preview.

## 18. Final instruction

Treat this specification as the authoritative creative and technical brief.

Preserve all established character and branding decisions.

Do not reopen settled design questions unless there is a genuine technical conflict.

When a minor implementation detail remains unspecified, select the simplest robust solution and document the choice.

Prioritize, in order:

1. Roosty's distinctive character and illustration quality.
2. Recognition and consistency across projects.
3. Accurate vector typography.
4. SVG portability and reproducibility.
5. Maintainability and configurability.

Begin with Phase 1: the canonical Roosty character and its actual SVG artwork.

This is the master creation prompt, not yet the generated logo. It deliberately requires approval of the initial Roosty illustration before the implementation proceeds, so an unsatisfactory mascot cannot become embedded throughout the generator and project templates.
