# Style guide

Defaults for future writing, websites and videos. Keep the taste consistent, not every project's content or palette identical. A specific owner-approved brief can override a default.

## Content: sound like a person

- Write short, useful notes in a natural, personal voice. Prefer plain words and contractions over brochure language or AI-sounding filler.
- Make each sentence earn its place. Do not pad an introduction, repeat the same point under several headings, or add a generic closing paragraph.
- Keep the user's facts, sequence and scope. Do not invent extra items, requirements, recommendations or firsthand experiences to fill a layout.
- Name tools generically unless the brand matters or is requested. Describe the useful behavior rather than promoting a vendor.
- Respect removals in spirit, not just word for word. Do not bring a rejected aside back under a new heading or a new phrasing.
- Separate practical facts from personal opinions. Verify changing factual details against an authoritative source and link the source where it is useful.

## UI: lean, coherent and readable

### Hierarchy and typography

- Use a small shared type scale, not a new size for every block.
- Default to one serif heading family at weight 400 or 500 and one sans-serif body family at 400. No italic headings.
- Keep card titles smaller than section titles. Set card and button text one pixel smaller than surrounding body text.
- Keep headings modest enough for the content. Where larger headings are needed, use tighter tracking, a tight line height and balanced lines; avoid a lone last word.
- Put the actual font choices and size values in the project's tokens. Reuse them consistently instead of scattering one-off values through components.

### Layout and spacing

- Keep the top lean: one clear title, useful context and a quick route into the content. No oversized empty hero or repeated title.
- Give distinct sections room to breathe, but keep related information together. Empty space should clarify structure, not delay the useful content.
- Define reusable spacing roles in the project, such as compact controls, grouped content and section breaks. Choose their values for that interface rather than copying another project's measurements.
- Do not add badges, decorative labels, duplicate buttons, repeated actions or visitor counters.
- Keep navigation and controls understandable. Compact does not mean tiny: retain at least 44px interaction targets, visible keyboard focus and readable contrast.
- Check narrow phones and short landscape windows. Sticky elements must not hide the destination or make controls unreachable.

### Color, imagery and motion

- Use a restrained, coherent palette with clear roles for background, surfaces, text, muted text, accents and borders. Preserve an approved project's colors during unrelated edits.
- Prefer the project's own illustrations and assets to generic stock imagery. Respect the original composition; do not crop artwork just to fill a template.
- Let the work lead. Do not add visual ornament or new features simply because they are easy to generate.
- Use motion to explain navigation or state. Keep it restrained and respect reduced-motion preferences.

## Video: show the thing, then end gently

- For a product video, show the real product being used from the start. Make it clear what it is; scenery or abstract visuals are not a substitute for the useful interaction.
- Do not add on-screen titles unless requested. Text already inside the product UI is part of the demonstration, not an added title card.
- Keep short trailers under 20 seconds by default. Show the essential flow at a readable pace; avoid painfully slow scrolling, skipped payoffs and abrupt endings.
- Build calmly, tighten the middle and finish gently. Favor soft transitions and small, smooth camera moves over jerky motion or flashy effects.
- Default to 16:9 unless the destination or brief calls for another format.

### Default illustrated look

- Soft, flat 2D gouache/watercolor on textured paper, with layered shapes and no outlines.
- Muted warm colors: sand, dusty terracotta, sage and soft pink-orange dusk, with deep blue for night. Use colored shadows, not harsh black contrast.
- Small, simple, faceless figures; ordinary proportions, consistent details and a light grain or dust texture.
- No neon, harsh shadows, heavy glow, 3D/video-game styling, photorealism, cartoony exaggeration or added logos/watermarks.
- If scoring a video, use gentle instrumental music: no voices, lyrics or sound effects by default.

For product trailers, keep the real interface primary; the illustrated look is for any artwork or supporting scenes, not a reason to invent a painted version of the UI. Low-contrast artwork must not make interface text or controls hard to read.

## Process: preserve intent and keep review explicit

- Give each new project its own repository. Do not put it in the personal site or another project's repository as a shortcut.
- If repository creation or access fails, stop and report it. Do not silently choose a fallback home.
- Deliver changes as focused, review-ready pull requests. Leave them unmerged; the owner reviews and merges. Previous permission to merge is not standing permission for later work.
- For UI changes, show current desktop and phone screenshots. For video work, provide the actual short render, not just a description of it.
- Keep the change within the brief. Do not turn a copy tweak into a new layout, or bring back a removed feature without being asked.
- Propose intentional changes to these shared rules in their own pull request. Do not silently turn a one-off experiment into a new default.
