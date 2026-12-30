# Anime studio

A local-first pipeline for 2D cel-shaded anime scenes. Target: a 24-30 second scene at 24 fps.

Status: planning. Nothing here has been run on a model yet.

- [Style bible](studio/style-bible.md)
- [Camera and impact direction](studio/direction.md)
- [Character sheet template](studio/character-sheet.md)
- [Test scene](studio/test-scene.md)
- [Tools shortlist](studio/tools.md)

## Pipeline

| Stage | Job | Candidate tool (to be tested) |
|---|---|---|
| 1. Adapt | Chapter to scene script | Local LLM through Ollama |
| 2. Board | Script to shot list | Local LLM, checked by a person |
| 3. Design | Character and location sheets | SDXL anime checkpoint (Illustrious family), one LoRA per character, in ComfyUI |
| 4. Block | Camera, staging, depth | Blender, simple mannequins and room geometry |
| 5. Keyframe | First, contact and last frames per shot | ComfyUI with pose, depth and lineart control from stage 4 |
| 6. Animate | Motion between keyframes | Wan 2.2 first/last-frame workflow; compare AniSora |
| 7. VFX | Slashes, impacts, debris, smoke | Separate layers, hand-drawn or Blender Grease Pencil |
| 8. Composite | Layers, shake, grade, sound, edit | Blender compositor and video editor |

A person approves the output of stages 2, 3 and 5 before the next stage starts.
Check each model's licence before publishing anything made with it.

## Agents

| Agent | Input | Output |
|---|---|---|
| Adapter | Chapter text | Scene beats and dialogue |
| Director | Beats, `direction.md` | Shot list: subject, lens, move, duration |
| Prompter | Shot list, character sheets | Per-keyframe prompts and control settings |
| Checker | Rendered frames, character sheets | Mismatches: face, costume, colour, screen direction |

## Build order

1. One character, front / 3/4 / side / back, consistent across 20 images.
2. One 3-second attack with a convincing hit.
3. The full [test scene](studio/test-scene.md).
4. Only then, adapt a chapter.

Novel text, trained weights and renders stay out of this repository.
