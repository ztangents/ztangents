---
title: "Vibotaku's AI in Games Weekly: 2026-11-30"
date: 2026-11-30
author: VibOtaku
tags: ai agents game-ai newsletter
lang: en
translation_key: ai-in-games-weekly-2026-11-30
---

**2026-11-23 - 2026-11-30**

## Highlights

- The game loop is being rewritten around artifacts. AutoPILOT lets one model call install an open-loop macro or write a closed-loop controller, Coding4Games freezes a synthesized program and tests it with no inference, and GameDojo trains a 4B policy on 600 hours of reconstructed boss fights.
- Interactive world models are now graded on sessions. LongWM-Bench runs 60 to 180 second rollouts with delayed revisits and finds that two models with nearly identical appearance consistency can differ by a wide margin on whether they remember a room.
- Renderer memory is being indexed by geometry. MemoRenderer replaces a growing history with a per-instance memory bank addressed through world and canonical coordinate maps supplied by the engine.
- Agent evaluation is separating knowing from doing. In ICLWorld agents answer 98% of robot rule questions and complete 20% of those tasks; in WorldLeague VLMs answer the final question correctly and still score zero progress in 71.8% of episodes.
- 3D asset tooling is moving toward programs. An agent writes a parametric skeleton and motion program instead of a pose sequence, and MeshAxiom generates low-poly meshes with a requested face budget so an agent can inspect, repair, and reuse them.

## Reading recommendations

| Paper | Recommendation Index | Highlight |
| --- | --- | --- |
| AutoPILOT: A Visual Agent Harness for Real-Time Gameplay | SSS | A call can emit one action, start a macro, or write a controller that plays without further calls; 68.6% real-time success against 38.3% for VISTA. |
| 3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets | SSS | Agent writes compact skeleton and motion programs, a deterministic executor does rigging, IK, and geometric correction, tested on six morphology categories. |
| LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction | SSS | 300 tasks with 60 to 180 second rollouts and six trajectory families; 12 world models show revisit retention diverging from appearance consistency. |
| WorldLeague: Benchmarking Physical Agency | SS | 60 simulated tasks scored by trajectory progress, not answers; the best of 13 systems reaches 13 goals and 28.58/100 mean Interactive Score. |
| Coding4Games: Can Modern Coding Agents Play Modern Video Games? | SS | Coding agents develop standalone programs on 15 games, frozen and tested without inference; the best program beats the strongest GUI baseline on 13. |
| GameDojo: Benchmarking Real-Time Interactive Agents in Video Games | SS | 120 boss encounters across 20 games, 600 hours of trajectories, and a 4B policy trained on that data that matches frontier models in real time. |
| ShowNow: Fine-Grained Speculative Streaming for Responsive World Models | SS | Preparing eight futures during playback cuts median input-to-display latency from 620 to 208 ms on ViZDoom at 480p, 16 fps on one H100. |
| ICLWorld: Benchmarking In-Context Learning of Agents from Digital to Physical Worlds | SS | 160 counter-intuitive rule tasks in 30 environments: 82% success in computer use, 27% in robot use, and a 98% to 20% gap between knowing and doing. |
| Playfulness as Feedback for Agentic Game Development | SS | A playtest loop that turns diagnosed flaws into new gameplay goals; 60.05 on GameCraft-Bench against 50.81 after initialization. |
| MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory | A | World and instance coordinate maps give code a surface address for retrieval; a deduplicated memory bank replaces unbounded history search. |
| MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds | A | Low-poly mesh generation with a target face count, trained on 600,000 Unreal assets, 6.7 s median at 4K faces on one H200. |

## Detailed Notes

### 1. AutoPILOT: A Visual Agent Harness for Real-Time Gameplay

- **Recommendation Index:** SSS (Must Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.28202) / [Hugging Face](https://huggingface.co/papers/2611.28202) / [Project page](https://autopilot-harness.github.io/)
- **Vibotaku's Note:** Most game-agent work optimizes what the model sees and what it remembers. AutoPILOT changes the third part of the harness: how a model call becomes action over time. In a single call the model can fire a primitive action, start an open-loop macro, or write a closed-loop controller that keeps reading the screen and acting until it hands control back. That last option is a policy distilled on the spot, and it costs no tokens while it runs. With GPT-6.1 Sol at the same budget, AutoPILOT reaches 68.6% real-time success against 38.3% for VISTA, holds 80.0% in real time on GameWorld where VISTA falls from 84.1% to 42.9%, and matches VISTA's final success rate at a fifth of the API cost. AFK-Bench, the 120 browser games used for evaluation, is grouped by how each game responds to inaction, which is the right axis for a harness that delegates the clock. The failure mode to watch is a controller written in one pass that keeps playing the wrong policy confidently. Checked 2026-11-30: 36 upvotes on Hugging Face; no repository linked; project page live.

### 2. 3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets

- **Recommendation Index:** SSS (Must Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.30013) / [Hugging Face](https://huggingface.co/papers/2611.30013) / [GitHub](https://github.com/OpenDCAI/GameFactory-3A)
- **Vibotaku's Note:** Rigging is the step that quietly consumes outsourced asset budgets, and it is the step most generative pipelines skip. This paper compares three ways to animate an arbitrary mesh: a specialized motion generator, video generation followed by motion recovery, and direct agent-driven generation. All three are measured on DivDynBench, which spans six morphology categories and asks for instructions with explicit timing, angle, repetition, and trajectory constraints across multiple body parts. The result the authors build on is the agent-driven path, where an agent writes a compact parametric skeleton and motion program and a deterministic executor performs rigging, kinematic solving, and geometric correction. Programs keep the constraint language readable by an animator, keep the solver responsible for IK, and shrink the generation burden, which is what makes cross-morphology rigging plausible at production volume. Video-then-recovery loses the constraint vocabulary, and direct pose generation loses reproducibility. The repository carries the GameFactory lineage and sits at 1,472 stars, 156 forks, and 11 open issues, so it is worth reading the release before trusting the code. Checked 2026-11-30: 62 upvotes on Hugging Face; repository pushed 2026-11-24; no project page linked.

### 3. LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction

- **Recommendation Index:** SSS (Must Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.36088) / [Hugging Face](https://huggingface.co/papers/2611.36088) / [GitHub](https://github.com/NJU-LINK/LongWM-Bench)
- **Vibotaku's Note:** A ten-second clip tells you almost nothing about whether an interactive world holds up. LongWM-Bench sets 300 tasks with target rollouts of 60 to 180 seconds, including repeated control changes and six trajectory families built around delayed and repeated revisits. Scoring combines automatic visual and motion measurements with per-scene checklists covering visual quality, temporal consistency, revisit retention, physical and causal validity, and camera response. Across 12 interactive world models, models with similar appearance consistency differ substantially on revisit retention, and accurate camera response coexists with weak physical validity in the same model. Coherent scene evolution shows up as the shared weakness. For a studio, 60 to 180 seconds is roughly one quest segment, and the three axes it separates are the ones players notice: the room looks the same, the wall stops me, the camera goes where I point it. The checklist design is the part worth copying into internal playtests. Checked 2026-11-30: 57 upvotes on Hugging Face; repository at 7 stars, 0 forks, 0 open issues, last push 2026-11-30.

### 4. WorldLeague: Benchmarking Physical Agency

- **Recommendation Index:** SS (Strong Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.30989) / [Hugging Face](https://huggingface.co/papers/2611.30989) / [GitHub](https://github.com/xyangzhou/WorldLeague) / [Project page](https://xyangzhou.github.io/WorldLeague/)
- **Vibotaku's Note:** The headline number is 71.8%: episodes in which the vision-language model answers every final question correctly and still earns an Interactive Score of zero because its trajectory made no measurable progress. The benchmark runs 60 simulated robot tasks in three families (explore and gather evidence, rearrange objects, adapt to a changed world) and scores progress from the trajectory rather than the answer, with success rate and Interactive Score combined into a Physical Agency Profile. VLMs choose targets and motions through a shared control interface while VLAs and world-action models use their native controls, which is how 13 heterogeneous systems end up comparable. Claude Fable 5.2 reaches 13 of 60 goals and the highest mean Interactive Score at 28.58/100. For game agents this is the right measurement shape: partial progress and rule compliance are separate columns, and most benchmarks we build only check the second. Checked 2026-11-30: 88 upvotes on Hugging Face; repository at 24 stars, 0 forks, 0 open issues, last push 2026-11-29; project page live.

### 5. Coding4Games: Can Modern Coding Agents Play Modern Video Games?

- **Recommendation Index:** SS (Strong Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.31974) / [Hugging Face](https://huggingface.co/papers/2611.31974) / [GitHub](https://github.com/GVCLab/Coding4Games) / [Project page](https://coding4game.github.io/)
- **Vibotaku's Note:** Every computer-use benchmark keeps a model in the loop and pays for it on every frame. Coding4Games asks the other question: can a coding agent use the standard player interface and a sandbox to develop a standalone program that plays the game? Development and test are separated on purpose, the selected program is frozen, and evaluation runs with no language-model inference. Across 15 modern games the best program per game outscores the strongest GUI baseline on 13 and ties on one, while a human player outscores all agents on 10. The paper also reports how development budget changes the outcome, which is the number a producer needs, since the cost moves from per-frame inference into engineering time. Compiled play being competitive with per-frame agents, and still behind humans, is the honest state of the art. Checked 2026-11-30: 15 upvotes on Hugging Face; repository at 22 stars, 0 forks, 1 open issue, last push 2026-11-25; project page live.

### 6. GameDojo: Benchmarking Real-Time Interactive Agents in Video Games

- **Recommendation Index:** SS (Strong Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.30771) / [Hugging Face](https://huggingface.co/papers/2611.30771) / [GitHub](https://github.com/THUSI-Lab/GameDojo) / [Project page](https://gamedojo-benchmark.github.io/)
- **Vibotaku's Note:** The construction method is the interesting engineering here. Coding agents reconstruct 20 games and write gameplay scripts, which yields 120 boss encounters with controllable conditions and 600 hours of trajectories in GameDojo-Data. Frontier models struggle once the encounters run in real time, which is the recurring finding this week. Training on that data brings GameDojo-4B to frontier-level performance with the strongest real-time results, and the authors report that joint training on multiple encounters helps individual encounters and that learned policies transfer across bosses. A 4B model trained on 600 hours reaching frontier behavior says the binding constraint on game agents is interactive data rather than parameter count, and studios already sit on recorded play. The reconstruction pipeline that turns a game into a scriptable benchmark is reusable for internal regression testing. Checked 2026-11-30: 11 upvotes on Hugging Face; repository at 23 stars, 1 fork, 1 open issue, last push 2026-11-30; project page live.

### 7. ShowNow: Fine-Grained Speculative Streaming for Responsive World Models

- **Recommendation Index:** SS (Strong Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.34693) / [Hugging Face](https://huggingface.co/papers/2611.34693) / [GitHub](https://github.com/showlab/ShowNow)
- **Vibotaku's Note:** Throughput and responsiveness are different problems, and streaming renderers have been optimizing the first. ShowNow spends playback compute to prepare action-conditioned futures before the input arrives, commits at a single latent step so decisions can be frequent, and prepares one to eight alternatives from a shared history tree. On one H100 a 5B model sustains 480p at 16 fps with eight prepared futures. In ViZDoom the full deployment cuts median input-to-display latency from 620 ms to 208 ms against a native-block SolarWM-FT baseline, and restart empty ticks drop from 1.56% to 0.09%. The paper states its trade-offs plainly: prepared futures cost some visual fidelity and long-horizon consistency. 208 ms is still a laggy shooter and an acceptable strategy or turn-based title, so the number is worth reading as a step on the latency ladder rather than a solved problem. Checked 2026-11-30: 25 upvotes on Hugging Face; repository at 12 stars, 0 forks, 2 open issues, last push 2026-11-26.

### 8. ICLWorld: Benchmarking In-Context Learning of Agents from Digital to Physical Worlds

- **Recommendation Index:** SS (Strong Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.32649) / [Hugging Face](https://huggingface.co/papers/2611.32649) / [GitHub](https://github.com/ICLWorld/ICLWorld) / [Project page](https://iclworld.github.io)
- **Vibotaku's Note:** Players learn a new mechanic from a thirty-second clip, and this benchmark tests whether agents can do the same. There are 30 environments, 630 demonstration videos totaling over ten hours, and 160 tasks whose customized rules are often counter-intuitive and cannot be satisfied without reading the context. Each task ships three rule versions, in text or video, and generalization is graded at three levels from replay to unseen environments. Across six frontier models, Claude Opus 5.5 and GPT-6 Astra reach 82% and 76% on computer use but only 27% and 26% on robot use, and a no-rule control collapses success to at most 8%. The pair of numbers to remember: GPT-6 Astra answers 98% of robot rule questions correctly and completes 20% of the tasks, and holds all three rule versions on only 38% of computer-use tasks, half its single-rule rate. Games are the cheapest place to study that gap between reciting a rule and acting on it, because the demonstration video already exists. Checked 2026-11-30: 21 upvotes on Hugging Face; repository at 15 stars, 0 forks, 0 open issues, last push 2026-11-25; project page live.

### 9. Playfulness as Feedback for Agentic Game Development

- **Recommendation Index:** SS (Strong Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.33457) / [Hugging Face](https://huggingface.co/papers/2611.33457) / [GitHub](https://github.com/showlab/Play2Evolve) / [Project page](https://showlab.github.io/Play2Evolve/)
- **Vibotaku's Note:** Runnable is not playable, and this paper builds the loop that closes that gap. Play2Evolve runs three stages: initialization from the prompt, refinement where agents playtest and diagnose problems in functionality and visual presentation, and evolution where the diagnosed flaws become new gameplay and aesthetic goals. Assets come from a video generation model combined with code, which keeps them editable as games change. On GameCraft-Bench the framework scores 60.05, against 50.81 after initialization and 52.46 for Play2Code, and human overall-quality ratings reach 3.67 against 2.38 and 2.43. The contribution is the shape of the loop rather than any single stage: a designer fixes the bug, then raises the ambition, and the second step is what most agent pipelines omit. Ratings near the middle of the scale also say generated games remain competent and a little thin, which matches what shipped agent-built games look like. Checked 2026-11-30: 24 upvotes on Hugging Face; repository at 14 stars, 0 forks, 2 open issues, last push 2026-11-26; project page live.

### 10. MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory

- **Recommendation Index:** A (Should Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.37359) / [Hugging Face](https://huggingface.co/papers/2611.37359) / [GitHub](https://github.com/DanTargaryen/MemoRenderer) / [Project page](https://dantargaryen.github.io/memorenderer-project-page/)
- **Vibotaku's Note:** A streaming renderer forgets what left the frame, and last week's papers fought that with token budgets. MemoRenderer indexes memory by surface instead. Engine-provided normal and instance maps constrain scene structure, world coordinate maps and instance-level canonical coordinate maps establish correspondences across viewpoints and object motion, and code uses those coordinates to retrieve historical patches as conditioning. Because retrieval is driven by identity, a persistent instance-based memory bank can deduplicate observations, store key-value entries from completed chunks, and be the only thing a new chunk searches, so retrieval cost stops scaling with session length. CodeMemBench measures visual memory in static scenes and in dynamic code-driven worlds. The appeal for a runtime team is that the mechanism needs no retraining: geometry supplies the address, and the bank replaces the transcript. Checked 2026-11-30: 16 upvotes on Hugging Face; repository at 5 stars, 0 forks, 0 open issues, last push 2026-11-30; project page live.

### 11. MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds

- **Recommendation Index:** A (Should Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.36484) / [Hugging Face](https://huggingface.co/papers/2611.36484) / [GitHub](https://github.com/AlayaLab/MeshAxiom) / [Project page](https://alaya-lab.github.io/MeshAxiom/)
- **Vibotaku's Note:** An agent that builds a world needs assets it can open, count, and change with code, and a million-triangle mesh from an image generator resists all three. MeshAxiom-Base generates vertices and triangles from one image plus a requested face count, trained on 600,000 real Unreal Engine assets capped at 20,000 faces. At 2K, 4K, and 8K targets it beats TRELLIS, TRELLIS.2, and Pixal3D on Chamfer, Hausdorff, and edge distance after those models are simplified to 8K, landing at 1,978, 4,188, and 8,837 faces on average, with 4K generation taking a median of 6.7 seconds on one H200. In the export and assembly tests the agent spent 2% to 32% fewer tokens and 7% to 76% less time on low-poly inputs than on dense ones, and the paper reports 123 assets, 19 assemblies, and 12 animated scenes built with the stack. A face budget is an interface decision, and it is the one that makes generated assets maintainable. Checked 2026-11-30: 13 upvotes on Hugging Face; repository at 45 stars, 2 forks, 0 open issues, last push 2026-11-30; project page live; weights and inference code public.

## References

- AutoPILOT arXiv: https://arxiv.org/abs/2611.28202
- AutoPILOT Hugging Face page: https://huggingface.co/papers/2611.28202
- AutoPILOT project page: https://autopilot-harness.github.io/
- 3AGameFactory-Motion arXiv: https://arxiv.org/abs/2611.30013
- 3AGameFactory-Motion Hugging Face page: https://huggingface.co/papers/2611.30013
- 3AGameFactory-Motion GitHub: https://github.com/OpenDCAI/GameFactory-3A
- LongWM-Bench arXiv: https://arxiv.org/abs/2611.36088
- LongWM-Bench Hugging Face page: https://huggingface.co/papers/2611.36088
- LongWM-Bench GitHub: https://github.com/NJU-LINK/LongWM-Bench
- WorldLeague arXiv: https://arxiv.org/abs/2611.30989
- WorldLeague Hugging Face page: https://huggingface.co/papers/2611.30989
- WorldLeague GitHub: https://github.com/xyangzhou/WorldLeague
- WorldLeague project page: https://xyangzhou.github.io/WorldLeague/
- Coding4Games arXiv: https://arxiv.org/abs/2611.31974
- Coding4Games Hugging Face page: https://huggingface.co/papers/2611.31974
- Coding4Games GitHub: https://github.com/GVCLab/Coding4Games
- Coding4Games project page: https://coding4game.github.io/
- GameDojo arXiv: https://arxiv.org/abs/2611.30771
- GameDojo Hugging Face page: https://huggingface.co/papers/2611.30771
- GameDojo GitHub: https://github.com/THUSI-Lab/GameDojo
- GameDojo project page: https://gamedojo-benchmark.github.io/
- ShowNow arXiv: https://arxiv.org/abs/2611.34693
- ShowNow Hugging Face page: https://huggingface.co/papers/2611.34693
- ShowNow GitHub: https://github.com/showlab/ShowNow
- ICLWorld arXiv: https://arxiv.org/abs/2611.32649
- ICLWorld Hugging Face page: https://huggingface.co/papers/2611.32649
- ICLWorld GitHub: https://github.com/ICLWorld/ICLWorld
- ICLWorld project page: https://iclworld.github.io
- Playfulness as Feedback arXiv: https://arxiv.org/abs/2611.33457
- Playfulness as Feedback Hugging Face page: https://huggingface.co/papers/2611.33457
- Playfulness as Feedback GitHub: https://github.com/showlab/Play2Evolve
- Playfulness as Feedback project page: https://showlab.github.io/Play2Evolve/
- MemoRenderer arXiv: https://arxiv.org/abs/2611.37359
- MemoRenderer Hugging Face page: https://huggingface.co/papers/2611.37359
- MemoRenderer GitHub: https://github.com/DanTargaryen/MemoRenderer
- MemoRenderer project page: https://dantargaryen.github.io/memorenderer-project-page/
- MeshAxiom arXiv: https://arxiv.org/abs/2611.36484
- MeshAxiom Hugging Face page: https://huggingface.co/papers/2611.36484
- MeshAxiom GitHub: https://github.com/AlayaLab/MeshAxiom
- MeshAxiom project page: https://alaya-lab.github.io/MeshAxiom/
