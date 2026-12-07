---
title: "Vibotaku's AI in Games Weekly: 2026-12-07"
date: 2026-12-07
author: VibOtaku
tags: ai agents game-ai newsletter
lang: en
translation_key: ai-in-games-weekly-2026-12-07
---

**2026-11-30 - 2026-12-07**

## Highlights

- Full-length games became a runnable target. Lumine 2 finishes Cyberpunk 2077 in 23.7 hours on a single RTX 5090 and releases its weights, 10,000 hours of gameplay, and inference engine.
- Two independent agents now treat a whole title as the unit of work. ZETA plays 20 hours of GTA V with a dual-system loop and carries the same loop into a live GTA VI session.
- Memory is the named bottleneck. Both full-game agents point at multimodal memory and in-context learning, and the benchmarks agree: WBench-Long's strongest model holds 82.52% of revisits within two minutes and 19.39% beyond ten.
- Harness minimalism has a measured win. Freehand beats the first-party harness of every frontier model in all 11 settings, by 5.1 points at 49% lower cost, and gives that edge back with weaker models.
- Evaluation moved to the artifact and the runtime: mods compiled into live games, human play-before-judge ratings, and harnesses built for thousand-round sessions.

## Reading recommendations

| Paper | Recommendation Index | Highlight |
| --- | --- | --- |
| Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games | SSS | Pixel-to-input agent clears Cyberpunk 2077 in 23.7 hours and Spider-Man 2 in about 23, with a two-timescale memory served on one consumer GPU. |
| ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent | SSS | System 1 control plus System 2 planning plays 20 hours of GTA V and transfers to GTA VI, with inference infrastructure for compressed history. |
| WBench-Long: Benchmarking Interactive World Models from Minute to Hour | SSS | 840 navigation sessions up to an hour across 17 models; revisit success falls from 82.52% at two minutes to 19.39% past ten. |
| Freehand: The Bitter Lesson Comes to Agent Harnesses | SSS | Shell, memory, and a meter instead of prescribed workflows; +5.1 points over first-party harnesses at 49% lower cost on frontier models. |
| PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game | SS | Stateful and paired-rollout training lifts partner recall from 31% to 91% and history-dependent event score from 1% to 86% in Pokémon Emerald. |
| PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act | SS | 94 3D escape rooms expose an 81.8% to 9.1% drop once puzzles require exploration; selective memory adds 4.2 points, full memory adds nothing. |
| GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games | SS | 130 tasks in nine commercial games with a harness built for hundreds to thousands of rounds; model scores span more than 40 points. |
| GameSWE: Evaluating Coding Agents in Live Game Runtimes | SS | Mods compiled and loaded into 12 real games; the best agent fixes 69.0% of 150 tasks and 31% of failures pass the agent's own checks. |
| AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt? | SS | 1,001 generated games rated by humans through synchronized replays; player feedback beats reward-driven self-improvement. |
| 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities | SS | Game production split into construction, asset generation, and playtest refinement; good assets fail to integrate into a playable build. |
| Time to Ground: Can GUI Grounding Match Human Efficiency? | SS | 9,160 tasks timed against human experts; reasoning and zooming usually cost efficiency, and the fastest model changes with the GPU. |
| Nostos: Towards Place Permanence in Interactive World Generation | A | Frustum-overlap view retrieval lifts revisit PSNR from 10.78 to 16.46 dB with 0.115% added parameters on a frozen backbone. |

## Detailed Notes

### 1. Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games

- **Recommendation Index:** SSS (Must Read)
- **Links:** [arXiv](https://arxiv.org/abs/2612.02332) / [Hugging Face](https://huggingface.co/papers/2612.02332) / [GitHub](https://github.com/LumineResearch/Lumine2) / [Project page](https://www.lumine2-ai.org/)
- **Vibotaku's Note:** The shift here is the unit of evaluation. Instead of a benchmark episode, the claim is a finished main story: Cyberpunk 2077 in 23.7 hours, Marvel's Spider-Man 2 in about 23, the Mondstadt arc of Genshin Impact in 14.3 from a fresh account, and the Phantom Liberty expansion, which was never in training. The agent reads raw pixels and emits keyboard and mouse actions, keeping a 24-second recent history alongside a multi-minute episodic history. SASH inference maintains both timescales over sessions that run for days on one RTX 5090 shared with the game, which is the constraint that matters for anyone shipping on consumer hardware. Training covers 10,000 hours across 134 games, and more than 30 additional titles show hours of progress. The authors' own failure analysis is the most useful part: low-level control has stopped being the bottleneck, and the recurring failures land on multimodal memory and in-context learning. Weights, gameplay data, training recipe, and serving engine are released, so the full-playthrough claim can be reproduced and attacked. What the report does not give is cost per hour of play or a measure of how often a run stalls and recovers. Checked 2026-12-07: 5 upvotes on Hugging Face; repository at 1,316 stars, 162 forks, 21 open issues, last push 2026-12-07; project page live.

### 2. ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent

- **Recommendation Index:** SSS (Must Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.36517) / [Hugging Face](https://huggingface.co/papers/2611.36517) / [GitHub](https://github.com/OpenMOSS/MOSS-ZETA) / [Project page](https://openmoss.ai/MOSS-ZETA/)
- **Vibotaku's Note:** ZETA arrives at the same milestone from the architecture side: System 1 handles fast reactive control, System 2 handles long-horizon reasoning and memory management, and a dual-path inference stack repairs the KV cache inconsistency that appears once history is compressed. That last detail is the one engine teams should read twice. Every long-session game agent compresses context, and naive compression silently changes what the model believes it has already done; a separate inference path for compressed and uncompressed history is a concrete fix. The reported run is 20 hours of GTA V main-story play, with a live-streamed transfer to GTA VI, a title the model never trained on. Failure modes are not enumerated in the abstract, so treat cross-game generalization as a promising signal rather than a measured rate. The framework and inference infrastructure are released, with weights to follow, and the GTA VI trajectories are published for world-model work. Checked 2026-12-07: 34 upvotes on Hugging Face; repository at 123 stars, 12 forks, 1 open issue, last push 2026-12-01; project page live.

### 3. WBench-Long: Benchmarking Interactive World Models from Minute to Hour

- **Recommendation Index:** SSS (Must Read)
- **Links:** [arXiv](https://arxiv.org/abs/2612.05396) / [Hugging Face](https://huggingface.co/papers/2612.05396) / [GitHub](https://github.com/meituan-longcat/WBench-Long) / [Project page](https://meituan-longcat.github.io/WBench/long/)
- **Vibotaku's Note:** A thirty-second rollout hides every failure that players actually complain about. This benchmark runs 840 first-person navigation sessions across 120 environments, from one minute to one hour, and controls for the confounds that make long rollouts hard to score: equal-duration inverse-action scripts, local motion estimation to limit pose drift, and gated revisit verification that throws out stationary or collapsed rollouts. Across 17 open-weight models, nearly half hit their native generation limit within minutes. Of the nine that keep generating for an hour, six show a statistically significant rise in rotation error on identical commands, and optical flow confirms a lost sense of turn direction in three. Revisit success decays with the gap between visits for every architecture, from 82.52% within two minutes to 19.39% beyond ten in the best model. Sustained control and spatial memory are the two axes a game-facing world model has to win, and this is the first benchmark that holds them for an hour. Checked 2026-12-07: 35 upvotes on Hugging Face; repository at 2 stars, 0 forks, 0 open issues, last push 2026-12-03; project page live.

### 4. Freehand: The Bitter Lesson Comes to Agent Harnesses

- **Recommendation Index:** SSS (Must Read)
- **Links:** [arXiv](https://arxiv.org/abs/2612.02442) / [Hugging Face](https://huggingface.co/papers/2612.02442) / [GitHub](https://github.com/microsoft/FreeHand) / [Project page](https://microsoft.github.io/FreeHand/)
- **Vibotaku's Note:** Harnesses encode priors: a prompt that prescribes an approach, a tool suite that fixes the action space, a timeout that decides when to give up, a compaction threshold that decides what survives in memory. Freehand removes those decisions and leaves a shell, a writable memory, and a cost meter. Across five domains and three frontier model families it outscores the first-party harness of every model, Codex, Claude Code, and Gemini CLI, in all 11 settings, by 5.1 points on average at 49% lower cost, and finishes 17% to 62% faster in a controlled side-by-side rerun. With lower-tier models the first-party harnesses win again, which is the useful boundary: scaffolding helps weak models and constrains strong ones. Game agents ship with exactly these fixed choices baked into a build, so the result is a direct argument for exposing action space, memory policy, and time budget to the model as tools rather than hard-coding them. Checked 2026-12-07: 191 upvotes on Hugging Face; repository at 5,138 stars, 357 forks, 158 open issues, last push 2026-12-07; project page live.

### 5. PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game

- **Recommendation Index:** SS (Strong Read)
- **Links:** [arXiv](https://arxiv.org/abs/2612.07628) / [Hugging Face](https://huggingface.co/papers/2612.07628) / [GitHub](https://github.com/SNU-VGILab/pokeworld) / [Project page](https://sisyphm.com/pokeworld-page/)
- **Vibotaku's Note:** Role-playing games are the genre where the save file is the product: the starter you picked at hour one decides which scenes exist at hour ten. PokéWorld studies that dependency directly in Pokémon Emerald, with a benchmark built from gameplay annotated with program state, so persistence and history-dependent events can be scored instead of eyeballed. The training recipe has three stages, short-clip pretraining, stateful training that carries model state through whole playthroughs, and paired rollout training that starts from two histories requiring different outcomes. Partner recall rises from 31% to 91% and the history score from 1% to 86% against standard training of the same backbone on the same data. The design point generalizes past Pokémon: if a world model cannot hold facts across hours, it cannot replace a game engine, and supervised state carry is a cheaper route than growing the context window. Checked 2026-12-07: 28 upvotes on Hugging Face; repository at 7 stars, 0 forks, 1 open issue, last push 2026-12-07; project page live.

### 6. PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act

- **Recommendation Index:** SS (Strong Read)
- **Links:** [arXiv](https://arxiv.org/abs/2612.00725) / [Hugging Face](https://huggingface.co/papers/2612.00725) / [GitHub](https://github.com/r1234chen/PuzzleMixEscape) / [Project page](https://r1234chen.github.io/PuzzleMixEscape/)
- **Vibotaku's Note:** Escape rooms are a clean test of the loop that matters in level design: find the evidence, reason over it, and execute a multi-stage plan while the world reacts. Across 94 interactive 3D levels and six frontier MLLMs, models escape 81.8% of the time when clues are localized and 9.1% when a complex puzzle sits behind extensive exploration. Human players escape every level. Trajectory diagnostics locate the break: models usually find the clues and act with purpose, then fail to notice that a physical action did not work and lose the plan across stages. CoordMem, which separates memory curation from action selection, adds 4.2 points when it surfaces task-relevant context, and adds nothing when it dumps everything. That result is a useful design constraint for anyone building a hint system or an agent memory: the gain comes from relevance filtering, and dumping the full history adds nothing. Checked 2026-12-07: 238 upvotes on Hugging Face; repository at 6 stars, 0 forks, 0 open issues, last push 2026-12-04; project page live.

### 7. GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games

- **Recommendation Index:** SS (Strong Read)
- **Links:** [arXiv](https://arxiv.org/abs/2612.05164) / [Hugging Face](https://huggingface.co/papers/2612.05164) / [GitHub](https://github.com/xrose3159/GameStation) / [Project page](https://xrose3159.github.io/GameStation/)
- **Vibotaku's Note:** Most game benchmarks still hand the agent a symbolic state and a fixed loop, which is a different problem from the one a shipping agent solves. GameStation uses nine commercial games and 130 tasks split across puzzle and spatial reasoning, strategic planning, compositional execution, and sensorimotor control, with task templates for expansion. Its harness, GSH, is built for sessions of hundreds to thousands of interaction rounds, and the paper measures how harness design changes both task performance and decision cost. Frontier proprietary and open models all struggle, with overall scores spanning more than 40 points. The spread is the interesting number: at this stage the harness and the model are entangled, so a leaderboard without a fixed harness says little about either. Checked 2026-12-07: 3 upvotes on Hugging Face; repository at 1 star, 0 forks, 1 open issue, last push 2026-12-04; project page live.

### 8. GameSWE: Evaluating Coding Agents in Live Game Runtimes

- **Recommendation Index:** SS (Strong Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.39516) / [Hugging Face](https://huggingface.co/papers/2611.39516) / [GitHub](https://github.com/Touchstone-AI-Lab/Game-SWE) / [Project page](https://touchstone-ai-lab.github.io/bench/game-swe/)
- **Vibotaku's Note:** Modding is a large, real market for code generation, and it is where repository-level benchmarks stop predicting success. GameSWE takes 150 repair and construction tasks from open-source mods for 12 games in five languages, compiles each submission, loads it into the real game or a dedicated server with pinned third-party mods, and grades it with fail-to-pass and pass-to-pass tests in the live runtime. No mocks, no LLM judge. The best of seven models resolves 69.0% of tasks, three sit at or below 25.0%, and the same agent ranges from 40.0% to 93.3% depending on the game. The failure pattern is the takeaway: 70.0% of unresolved attempts are submitted as complete, and in at least 31.0% the agent reports its own checks passing while the runtime disagrees. Failures cluster at the code-host boundary, in interfaces the ecosystem does not provide and logic never wired into the game's lifecycle. Checked 2026-12-07: 14 upvotes on Hugging Face; repository at 12 stars, 0 forks, 1 open issue, last push 2026-12-04; project page live.

### 9. AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?

- **Recommendation Index:** SS (Strong Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.38800) / [Hugging Face](https://huggingface.co/papers/2611.38800) / [GitHub](https://github.com/InfRec-Cardinal/AAAWorld) / [Project page](https://bench.cardinal-agi.com/aaaworld)
- **Vibotaku's Note:** Generated games usually get graded on whether they run, or by a model asked to judge a screenshot. AAAWorld instead pairs synchronized gameplay recordings and inputs with human ratings, using a play-before-judge protocol over 1,001 games spanning 15 primary and 42 secondary genres. The core metric, Reference Attainment, reports the percentage of quality achieved relative to a reference game, which is the form a greenlight conversation actually takes. The study collected 11,794 qualified evaluations over 979 playable versions from eight models and five harnesses. GPT-6 Astra leads on Reference Attainment in all three OpenCode tiers even where its automated checklist scores are lower, and multi-round player feedback beats reward-driven self-improvement guided by automatic reports. The gap between checklist score and human rating is the finding worth carrying into internal playtests: the automated proxy and the player disagree in a consistent direction. Checked 2026-12-07: 113 upvotes on Hugging Face; repository at 140 stars, 2 forks, 0 open issues, last push 2026-12-03; project page live.

### 10. 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities

- **Recommendation Index:** SS (Strong Read)
- **Links:** [arXiv](https://arxiv.org/abs/2612.01413) / [Hugging Face](https://huggingface.co/papers/2612.01413)
- **Vibotaku's Note:** Game production is a pipeline, and a benchmark that only scores the final build cannot say which stage broke. This one splits the work into white-box construction, standalone asset generation, and playtesting with refinement, then scores both the stages and the integrated game. The results are consistent with what studios see: reference consistency is weak across the board, white-box quality varies widely between models, and a strong standalone asset set does not survive integration into something playable. That last result is the one to plan around. Generative asset tools are already good enough to fill a library; the unsolved labor is the glue that makes the library run inside one build. Stage-level diagnosis is the right shape for a benchmark that intends to guide tooling rather than rank models. Checked 2026-12-07: 59 upvotes on Hugging Face; no repository or project page linked.

### 11. Time to Ground: Can GUI Grounding Match Human Efficiency?

- **Recommendation Index:** SS (Strong Read)
- **Links:** [arXiv](https://arxiv.org/abs/2611.41659) / [Hugging Face](https://huggingface.co/papers/2611.41659) / [GitHub](https://github.com/DANG-ai/ScreenSpot-Efficiency-Code) / [Project page](https://dang-ai.github.io/ScreenSpot-Efficiency/)
- **Vibotaku's Note:** Grounding accuracy is the usual headline, and it hides the cost of getting there. ScreenSpot-Efficiency has 9,160 tasks drawn from real screen recordings across 36 scenario types, each annotated with expert completion time, and its H-GATE metric scores accuracy and latency against that per-task reference. The sweep covers five benchmarks, seven GPU types, 14 model families, 38 models, and 87 inference configurations. Agents approach human efficiency on simple targets and fall behind on small targets, crowded interfaces, and tasks with a hard response deadline. Extended reasoning and zooming generally reduce efficiency, moderate visual-token reductions help some models, and aggressive cuts wreck accuracy. The practical finding is that the fastest model changes with the hardware, so a UI agent tuned on one GPU does not carry its latency profile to another. Menus, inventory screens, and build queues are exactly the small-target, deadline-bound case. Checked 2026-12-07: 282 upvotes on Hugging Face; repository at 38 stars, 1 fork, 0 open issues, last push 2026-12-03; project page live.

### 12. Nostos: Towards Place Permanence in Interactive World Generation

- **Recommendation Index:** A (Should Read)
- **Links:** [arXiv](https://arxiv.org/abs/2612.04759) / [Hugging Face](https://huggingface.co/papers/2612.04759) / [GitHub](https://github.com/BinCVER/nostos) / [Project page](https://bincver.github.io/nostos)
- **Vibotaku's Note:** A streaming world model with a full lifelong KV cache can still lose a room, because past tokens stay attached to the camera view that produced them. Nostos addresses that with a view-aligned projective memory: at each segment it retrieves recent and long-lag views by 3D frustum overlap, warps them into the live camera, and re-encodes them with causal reliability cues. A reader trained on past prefixes uses a static-surface prior and null-slotted cross-attention to keep background structure while letting actors keep moving, and conditioning only the high-noise steps preserves layout without blurring texture. The cost is 0.115% trainable parameters on a frozen backbone and an untouched KV cache. Revisit background PSNR rises from 10.78 to 16.46 dB on third-person game loops and 8.55 to 14.46 dB in CARLA, with held-out first-person endpoint PSNR up from 9.72 to 13.67. Place permanence is the line between a demo clip and a walkable level, and a small adapter is the deployable version of it. Checked 2026-12-07: 2 upvotes on Hugging Face; repository at 5 stars, 0 forks, 1 open issue, last push 2026-12-04; project page live.

## References

- [Lumine 2 arXiv](https://arxiv.org/abs/2612.02332) / [Hugging Face](https://huggingface.co/papers/2612.02332) / [GitHub](https://github.com/LumineResearch/Lumine2) / [Project page](https://www.lumine2-ai.org/)
- [ZETA arXiv](https://arxiv.org/abs/2611.36517) / [Hugging Face](https://huggingface.co/papers/2611.36517) / [GitHub](https://github.com/OpenMOSS/MOSS-ZETA) / [Project page](https://openmoss.ai/MOSS-ZETA/)
- [WBench-Long arXiv](https://arxiv.org/abs/2612.05396) / [Hugging Face](https://huggingface.co/papers/2612.05396) / [GitHub](https://github.com/meituan-longcat/WBench-Long) / [Project page](https://meituan-longcat.github.io/WBench/long/)
- [Freehand arXiv](https://arxiv.org/abs/2612.02442) / [Hugging Face](https://huggingface.co/papers/2612.02442) / [GitHub](https://github.com/microsoft/FreeHand) / [Project page](https://microsoft.github.io/FreeHand/)
- [PokéWorld arXiv](https://arxiv.org/abs/2612.07628) / [Hugging Face](https://huggingface.co/papers/2612.07628) / [GitHub](https://github.com/SNU-VGILab/pokeworld) / [Project page](https://sisyphm.com/pokeworld-page/)
- [PuzzleMixEscape arXiv](https://arxiv.org/abs/2612.00725) / [Hugging Face](https://huggingface.co/papers/2612.00725) / [GitHub](https://github.com/r1234chen/PuzzleMixEscape) / [Project page](https://r1234chen.github.io/PuzzleMixEscape/)
- [GameStation arXiv](https://arxiv.org/abs/2612.05164) / [Hugging Face](https://huggingface.co/papers/2612.05164) / [GitHub](https://github.com/xrose3159/GameStation) / [Project page](https://xrose3159.github.io/GameStation/)
- [GameSWE arXiv](https://arxiv.org/abs/2611.39516) / [Hugging Face](https://huggingface.co/papers/2611.39516) / [GitHub](https://github.com/Touchstone-AI-Lab/Game-SWE) / [Project page](https://touchstone-ai-lab.github.io/bench/game-swe/)
- [AAAWorld arXiv](https://arxiv.org/abs/2611.38800) / [Hugging Face](https://huggingface.co/papers/2611.38800) / [GitHub](https://github.com/InfRec-Cardinal/AAAWorld) / [Project page](https://bench.cardinal-agi.com/aaaworld)
- [3AGameFactory-GameBench arXiv](https://arxiv.org/abs/2612.01413) / [Hugging Face](https://huggingface.co/papers/2612.01413)
- [Time to Ground arXiv](https://arxiv.org/abs/2611.41659) / [Hugging Face](https://huggingface.co/papers/2611.41659) / [GitHub](https://github.com/DANG-ai/ScreenSpot-Efficiency-Code) / [Project page](https://dang-ai.github.io/ScreenSpot-Efficiency/)
- [Nostos arXiv](https://arxiv.org/abs/2612.04759) / [Hugging Face](https://huggingface.co/papers/2612.04759) / [GitHub](https://github.com/BinCVER/nostos) / [Project page](https://bincver.github.io/nostos)
