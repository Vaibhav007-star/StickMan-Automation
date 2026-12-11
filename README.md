# 🎬 StickMan Automation — Explainer Video Production Pack

[![Style](https://img.shields.io/badge/Style-2D_Vector_Stickman-F97316?style=flat-square)](#)
[![Aspect Ratio](https://img.shields.io/badge/Format-16:9_Widescreen-38BDF8?style=flat-square)](#)
[![Scenes](https://img.shields.io/badge/Scenes-99_Frames-10B981?style=flat-square)](#)

> **End-to-end StickMan explainer video production pipeline featuring character consistency sheets, structured narration scripts, scene-by-scene prompt tables, bulk generation prompts, voiceover audio, and rendered 16:9 scene assets.**

---

## 📂 Repository Structure

```text
StickMan-Automation/
├── Day1_Prompt_Pack.md        # Master workflow, style/character lock blocks, and production checklist
├── Day1_script.txt            # Clean narration script (~737 words) for TTS voiceover synthesis
├── Day1_scene_table.csv       # 99-scene mapping of narration lines to locked visual prompts
├── Day1_bulk_prompts.txt      # Line-by-line bulk image generation prompts
├── day1_voice.mp3             # Generated voiceover audio track
├── day1_test/                 # Locked character reference sheets (character_sheet_v2.png, ponytail)
└── day1_output/
    ├── images/                # 99 rendered 16:9 scenes (001.png – 099.png)
    ├── timings.csv            # Scene timing alignment table
    └── log.txt                # Generation log
```

---

## 🔄 Production Workflow

1. **Character & Style Lock (`day1_test/`, `Day1_Prompt_Pack.md`):** Locks the 2D flat vector stickman mascot (white round head, black dot eyes, round glasses, rust-orange hoodie) and secondary character to prevent visual drift across 99 scenes.
2. **Voiceover Synthesis (`Day1_script.txt` ➔ `day1_voice.mp3`):** Narration script formatted for clean neural TTS generation.
3. **Bulk Scene Generation (`Day1_bulk_prompts.txt` ➔ `day1_output/images/`):** Generates 99 consistent 16:9 widescreen frames aligned to `Day1_scene_table.csv` and `day1_output/timings.csv`.

---

## 👤 Author
**Vaibhav**
- GitHub: [@Vaibhav007-star](https://github.com/Vaibhav007-star)
