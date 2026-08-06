# Image prompt rules

Build the prompt as a production brief. Put decisions in observable terms and remove adjectives that do not change the result.

## Required specification

1. **Purpose:** placement, audience, crop, and communication goal.
2. **Subject:** identity, action, expression, proportions, and what must remain recognizable.
3. **Scene:** location, time, weather, surfaces, relevant objects, and spatial relationships.
4. **Composition:** orientation, framing, subject position, negative space, depth planes, and crop limits.
5. **Viewpoint:** camera height, angle, plausible lens behavior, or illustration perspective.
6. **Light:** source, direction, size/softness, color, falloff, and motivated practical lights.
7. **Materials:** specific texture, finish, wear, seams, grain, reflections, and edge behavior.
8. **Imperfection:** only plausible details, such as creases, fingerprints, uneven paint, flyaway hair, or weathering.
9. **Color:** named limits and relationships, not a default blue-purple-orange cinematic grade.
10. **Text and marks:** exact copy, location, legibility, logo handling, and whether text should be composited later.
11. **Exclusions:** failure modes relevant to this image.
12. **Acceptance:** concrete visual tests for a successful result.

## Avoid generic generation cues

Remove unsupported combinations such as cinematic, ultra-detailed, award-winning, ethereal, 8K, HDR, dramatic depth of field, volumetric glow, holographic particles, and perfect symmetry. Keep one only when the deliverable genuinely needs it and explain the visible result it should produce.

For people, request natural skin texture and plausible anatomy without degrading the subject. For products, request consistent geometry, readable branding, contact shadows, and material-specific reflections. For environments, make every light source and shadow direction plausible.

Models may still fail at hands, lettering, logos, repeated objects, reflections, and precise counts. Treat negative constraints as risk reduction, not guarantees; recommend compositing exact typography or identity marks in post when accuracy matters.

## Prompt assembly

Write the positive production prompt in coherent prose grouped by subject, setting, composition, light, and material. Put prohibitions in a separate negative-constraints block. End with acceptance criteria that a reviewer can observe without guessing intent.
