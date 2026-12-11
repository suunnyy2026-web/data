---
name: food-image-selector
description: Select and improve the three most appealing images from a set of five food photos, then save the results in a food-specific subfolder. Use when a user provides five candidate food images and asks for popular-looking selections, edits, or organized output.
---

# Food Image Selector

Choose the three strongest food photos from each five-image set, improve them, and save the final versions without altering the originals.

## Workflow

1. Identify each food group and verify that it contains five candidate images. If grouping is ambiguous, ask before editing.
2. Inspect all five images together. Rank them using appetizing presentation, clear food subject, lighting and color, sharpness, composition, authenticity, and suitability for the intended audience. Do not infer popularity from personal identity or protected traits.
3. Keep the top three distinct images. Prefer variety in angle or composition when quality is comparable; do not keep near-duplicates.
4. Edit only the selected copies. Apply restrained corrections: crop or straighten when useful, improve exposure/white balance/color, recover detail, reduce distracting background elements when possible, and preserve realistic food color and texture. Do not add misleading ingredients, labels, logos, or text unless requested.
5. Create a subfolder for each food group beneath the requested output directory. Use a filesystem-safe food name, and avoid overwriting existing files by adding a numeric suffix when needed.
6. Save exactly three final images per food group in the subfolder. Preserve the source format when practical; otherwise use high-quality JPG or PNG. Keep original files untouched.
7. Report the selected filenames, output folders, and any groups that had fewer than five usable images or needed clarification.

## Output naming

Use a stable, sortable pattern such as `01_<food-name>_selected.<ext>`, `02_<food-name>_selected.<ext>`, and `03_<food-name>_selected.<ext>`. If the source set has meaningful filenames, retain them in a short suffix when this improves traceability.

## Quality gate

Before delivery, confirm that every food subfolder contains exactly three newly created final images, each opens successfully, and no original candidate was modified. If an edit would make the food look artificial or materially different from the source, revert that edit and keep the more natural version.
