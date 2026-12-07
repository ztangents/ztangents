---
title: "念力宅的游戏AI周报：2026-12-07"
date: 2026-12-07
author: VibOtaku
tags: ai agents game-ai newsletter
lang: zh
translation_key: ai-in-games-weekly-2026-12-07
---

**2026-11-30 - 2026-12-07**

## 本周精彩研究

- 完整长度的游戏成了可以跑的目标。Lumine 2 在单张 RTX 5090 上用 23.7 小时打通《赛博朋克 2077》，并开放模型权重、一万小时游玩数据和推理引擎。
- 两个独立团队都把"整部游戏"当作工作单位。ZETA 用快慢双系统在 GTA V 里玩了 20 小时主线，同一套循环又带进了 GTA VI 的直播。
- 记忆被明确点名为瓶颈。两个通关 agent 都指向多模态记忆和上下文学习，基准的结论一致：WBench-Long 里最强的模型两分钟内重访成功率 82.52%，超过十分钟只剩 19.39%。
- Harness 极简主义有了可测的收益。Freehand 在全部 11 个设置上赢过每个前沿模型的第一方 harness，平均高 5.1 分、成本低 49%，换成弱一些的模型又把这个优势交了回去。
- 评测开始落到产物和运行时上：mod 编译进真实游戏、人类先玩后评的打分、以及为上千回合会话搭建的 harness。

## 推荐阅读

| 文章 | 推荐度 | 重点 |
| --- | --- | --- |
| Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games | SSS | 像素到输入的 agent 用 23.7 小时通关《赛博朋克 2077》，《漫威蜘蛛侠 2》约 23 小时，双时间尺度记忆跑在一张消费级显卡上。 |
| ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent | SSS | System 1 控制加 System 2 规划，在 GTA V 完成 20 小时主线并迁移到 GTA VI，附带压缩历史的推理基础设施。 |
| WBench-Long: Benchmarking Interactive World Models from Minute to Hour | SSS | 840 段最长一小时的导航会话，17 个模型；重访成功率从两分钟的 82.52% 掉到十分钟后的 19.39%。 |
| Freehand: The Bitter Lesson Comes to Agent Harnesses | SSS | 只给 shell、记忆和计费表，不规定工作流；前沿模型上比第一方 harness 高 5.1 分，成本低 49%。 |
| PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game | SS | 状态化训练加配对 rollout，把《绿宝石》里的伙伴记忆从 31% 提到 91%，历史事件分从 1% 提到 86%。 |
| PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act | SS | 94 个 3D 密室暴露 81.8% 到 9.1% 的落差；选择性记忆加 4.2 分，全量记忆加零分。 |
| GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games | SS | 9 款商业游戏、130 个任务，harness 支持数百到数千回合；模型总分跨度超过 40 分。 |
| GameSWE: Evaluating Coding Agents in Live Game Runtimes | SS | mod 编译后载入 12 款真实游戏；最好的 agent 解决 69.0% 的 150 个任务，31% 的失败能过 agent 自检。 |
| AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt? | SS | 1,001 个生成游戏由人类对照同步录像打分；玩家反馈优于奖励驱动的自我改进。 |
| 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities | SS | 把游戏生产拆成白盒构建、独立资产生成、试玩迭代三段；好资产装不进可玩版本。 |
| Time to Ground: Can GUI Grounding Match Human Efficiency? | SS | 9,160 个任务对照人类专家耗时；推理和缩放通常拖低效率，最快的模型随 GPU 变化。 |
| Nostos: Towards Place Permanence in Interactive World Generation | A | 按视锥重叠检索历史视角，在冻结骨干上加 0.115% 参数，重访 PSNR 从 10.78 提到 16.46 dB。 |

## 文章小记

### 1. Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games

- **推荐度：** SSS（必读）
- **链接：** [arXiv](https://arxiv.org/abs/2612.02332) / [Hugging Face](https://huggingface.co/papers/2612.02332) / [GitHub](https://github.com/LumineResearch/Lumine2) / [项目主页](https://www.lumine2-ai.org/)
- **念力宅的话:** 这里变的是评测单位。过去是一个基准回合，现在是一条完整主线：《赛博朋克 2077》23.7 小时，《漫威蜘蛛侠 2》约 23 小时，新账号开局 14.3 小时走完《原神》蒙德主线，还包括训练时从未见过的《往日之影》资料片。agent 直接读像素、输出键鼠动作，维护 24 秒的近期历史和数分钟的情节历史。SASH 推理让这两个时间尺度在长达数天的会话里维持住，而且跑在一张和游戏共用的 RTX 5090 上——对任何要在消费级硬件上落地的团队，这条约束才是关键。训练数据是 134 款游戏、一万多小时，另外 30 多款游戏能做出数小时的实质进展。最有价值的是作者自己的失败分析：底层控制已经不是瓶颈，反复出现的失败落在多模态记忆和上下文学习上。权重、游玩数据、训练配方和推理引擎都已公开，完整通关这件事因此可以被复现，也可以被质疑。报告没有给的是每游戏小时的调用成本，以及一次运行卡住后恢复的频率。2026-12-07 核查：Hugging Face 5 个赞；仓库 1,316 star、162 fork、21 个未关闭 issue，最后推送 2026-12-07；项目主页可访问。

### 2. ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent

- **推荐度：** SSS（必读）
- **链接：** [arXiv](https://arxiv.org/abs/2611.36517) / [Hugging Face](https://huggingface.co/papers/2611.36517) / [GitHub](https://github.com/OpenMOSS/MOSS-ZETA) / [项目主页](https://openmoss.ai/MOSS-ZETA/)
- **念力宅的话:** ZETA 从架构一侧抵达同一个里程碑：System 1 负责快速反应控制，System 2 负责长程推理和记忆管理，双路推理栈修掉了历史压缩之后出现的 KV cache 不一致。最后这个细节值得引擎团队读两遍。所有长会话游戏 agent 都会压缩上下文，而朴素的压缩会悄悄改变模型以为自己已经做过的事；给压缩和未压缩历史各留一条推理路径，是一个具体可抄的修法。报告的成绩是 20 小时 GTA V 主线，以及一次面向 GTA VI 的直播迁移，后者完全没在训练里出现过。摘要没有列出失败模式，跨游戏泛化可以当作有希望的信号，还谈不上测出来的比率。框架和推理基础设施已公开，权重随后放出，GTA VI 的轨迹数据也一并发布给世界模型研究使用。2026-12-07 核查：Hugging Face 34 个赞；仓库 123 star、12 fork、1 个未关闭 issue，最后推送 2026-12-01；项目主页可访问。

### 3. WBench-Long: Benchmarking Interactive World Models from Minute to Hour

- **推荐度：** SSS（必读）
- **链接：** [arXiv](https://arxiv.org/abs/2612.05396) / [Hugging Face](https://huggingface.co/papers/2612.05396) / [GitHub](https://github.com/meituan-longcat/WBench-Long) / [项目主页](https://meituan-longcat.github.io/WBench/long/)
- **念力宅的话:** 三十秒的 rollout 会把玩家真正抱怨的问题全藏起来。这个基准跑 840 段第一人称导航会话，覆盖 120 个环境，时长一分钟到一小时，并且处理了长 rollout 最难打分的那几个混淆项：等时长的逆向动作脚本、用局部运动估计限制位姿漂移、以及把静止或塌掉的 rollout 剔掉的带门控重访验证。17 个开放权重模型里，接近一半在几分钟内就撞到原生生成上限。能连续生成一小时的 9 个模型里，有 6 个在相同指令下转向误差显著上升，光流确认其中 3 个已经丢了转向方向感。所有架构的重访成功率都随访问间隔衰减，最强的模型两分钟内还有 82.52%，超过十分钟只剩 19.39%。持续控制和空间记忆是面向游戏的世界模型必须赢下的两条轴，这是第一个把两者按住一小时的基准。2026-12-07 核查：Hugging Face 35 个赞；仓库 2 star、0 fork、0 未关闭 issue，最后推送 2026-12-03；项目主页可访问。

### 4. Freehand: The Bitter Lesson Comes to Agent Harnesses

- **推荐度：** SSS（必读）
- **链接：** [arXiv](https://arxiv.org/abs/2612.02442) / [Hugging Face](https://huggingface.co/papers/2612.02442) / [GitHub](https://github.com/microsoft/FreeHand) / [项目主页](https://microsoft.github.io/FreeHand/)
- **念力宅的话:** Harness 里塞满了先验：提示词规定解题路线，工具集固定动作空间，超时决定何时放弃，压缩阈值决定什么留在记忆里。Freehand 把这些决定全部拿掉，只留下一个 shell、一块可写的记忆和一个成本计。在五个领域、三个前沿模型家族上，它在全部 11 个设置里都赢过每个模型的第一方 harness——Codex、Claude Code、Gemini CLI——平均高 5.1 分，成本低 49%，受控的同场重跑里快 17% 到 62%。换成弱一些的模型，第一方 harness 又赢回来，这条边界才是有用的部分：脚手架帮弱模型，也束缚强模型。游戏 agent 出厂时恰好把这些固定选择焊进构建里，所以这个结果直接支持一种做法：把动作空间、记忆策略、时间预算作为工具交给模型，而不是写死在 harness 里。2026-12-07 核查：Hugging Face 191 个赞；仓库 5,138 star、357 fork、158 个未关闭 issue，最后推送 2026-12-07；项目主页可访问。

### 5. PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game

- **推荐度：** SS（强烈推荐）
- **链接：** [arXiv](https://arxiv.org/abs/2612.07628) / [Hugging Face](https://huggingface.co/papers/2612.07628) / [GitHub](https://github.com/SNU-VGILab/pokeworld) / [项目主页](https://sisyphm.com/pokeworld-page/)
- **念力宅的话:** RPG 是存档本身就是产品的品类：第一小时选的御三家，决定第十小时会出现哪些剧情。PokéWorld 直接在《绿宝石》里研究这层依赖，基准由带程序状态标注的游玩过程构成，持久性和历史相关事件因此可以打分，而不是靠肉眼判断。训练配方分三段：短片预训练、把模型状态带过整周目的状态化训练、以及从两段需要不同结局的历史出发的配对 rollout 训练。伙伴记忆从 31% 提到 91%，历史分从 1% 提到 86%，对照组是同一骨干、同一数据、同样训练步数的标准训练。这个设计点可以搬出宝可梦：世界模型如果守不住跨小时的事实，就替代不了游戏引擎，而有监督的状态携带比一味扩大上下文窗口便宜得多。2026-12-07 核查：Hugging Face 28 个赞；仓库 7 star、0 fork、1 个未关闭 issue，最后推送 2026-12-07；项目主页可访问。

### 6. PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act

- **推荐度：** SS（强烈推荐）
- **链接：** [arXiv](https://arxiv.org/abs/2612.00725) / [Hugging Face](https://huggingface.co/papers/2612.00725) / [GitHub](https://github.com/r1234chen/PuzzleMixEscape) / [项目主页](https://r1234chen.github.io/PuzzleMixEscape/)
- **念力宅的话:** 密室是关卡设计里最关键那个循环的干净测试：找证据、推理、在世界反馈中执行多阶段计划。94 个可交互 3D 关卡、六个前沿 MLLM，线索集中时模型逃脱率 81.8%，复杂谜题背后还要大范围探索时掉到 9.1%。人类玩家每一关都能过。轨迹诊断指出了断点：模型通常能找到线索，行动也有目的，却察觉不到一次物理动作没有生效，并且跨阶段丢掉计划。CoordMem 把记忆整理和动作选择拆开，只把任务相关上下文递上去时提升 4.2 分，把全部记忆倾倒进去时提升为零。这个结果对做提示系统或 agent 记忆的人是条设计约束：收益来自相关性过滤，全量历史本身不带来任何东西。2026-12-07 核查：Hugging Face 238 个赞；仓库 6 star、0 fork、0 未关闭 issue，最后推送 2026-12-04；项目主页可访问。

### 7. GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games

- **推荐度：** SS（强烈推荐）
- **链接：** [arXiv](https://arxiv.org/abs/2612.05164) / [Hugging Face](https://huggingface.co/papers/2612.05164) / [GitHub](https://github.com/xrose3159/GameStation) / [项目主页](https://xrose3159.github.io/GameStation/)
- **念力宅的话:** 多数游戏基准仍然把符号化状态和固定循环交给 agent，这跟真正上线的 agent 面对的问题是两件事。GameStation 用 9 款商业游戏和 130 个任务，分成解谜与空间推理、策略规划、组合执行、感觉运动控制四类，任务模板可以继续扩展。它的 harness（GSH）是为数百到数千回合的会话搭的，论文同时测量了 harness 设计如何改变任务表现和决策成本。前沿闭源模型和开放模型全都吃力，总分跨度超过 40 分。这个跨度才是有意思的数字：现阶段 harness 和模型是缠在一起的，固定不了 harness 的榜单说明不了其中任何一项。2026-12-07 核查：Hugging Face 3 个赞；仓库 1 star、0 fork、1 个未关闭 issue，最后推送 2026-12-04；项目主页可访问。

### 8. GameSWE: Evaluating Coding Agents in Live Game Runtimes

- **推荐度：** SS（强烈推荐）
- **链接：** [arXiv](https://arxiv.org/abs/2611.39516) / [Hugging Face](https://huggingface.co/papers/2611.39516) / [GitHub](https://github.com/Touchstone-AI-Lab/Game-SWE) / [项目主页](https://touchstone-ai-lab.github.io/bench/game-swe/)
- **念力宅的话:** Mod 是一个规模不小、真实存在的代码生成市场，也正好是仓库级基准失去预测力的地方。GameSWE 从 12 款游戏的开源 mod 里取了 150 个修复和构建任务，覆盖五种语言；每次提交都会编译，连同锁定的第三方 mod 一起载入真实游戏或专用服务器，用 fail-to-pass 和 pass-to-pass 在活运行时里判分。没有 mock，也没有 LLM 评委。七个模型里最好的解决 69.0%，三个模型在 25.0% 及以下，同一个 agent 在不同游戏上的成功率从 40.0% 到 93.3%。失败模式才是重点：70.0% 的未解决尝试被 agent 当作完成提交，至少 31.0% 的情况下 agent 报告自检通过而运行时不同意。失败集中在代码与宿主的边界上——生态没有提供的接口、代码之外的宿主约定、以及没有接进游戏生命周期的逻辑。2026-12-07 核查：Hugging Face 14 个赞；仓库 12 star、0 fork、1 个未关闭 issue，最后推送 2026-12-04；项目主页可访问。

### 9. AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?

- **推荐度：** SS（强烈推荐）
- **链接：** [arXiv](https://arxiv.org/abs/2611.38800) / [Hugging Face](https://huggingface.co/papers/2611.38800) / [GitHub](https://github.com/InfRec-Cardinal/AAAWorld) / [项目主页](https://bench.cardinal-agi.com/aaaworld)
- **念力宅的话:** 生成出来的游戏通常按"能不能跑"打分，或者让一个模型看截图来判。AAAWorld 换成同步的游玩录像、输入和人类评分配对，用"先玩后评"协议覆盖 1,001 个游戏、15 个主类型和 42 个次类型。核心指标 Reference Attainment 报告相对参考游戏达到了多少质量，这正是立项会上真正使用的形式。研究收集了 11,794 份有效评估，覆盖 979 个可玩版本、八个模型、五个 harness。GPT-6 Astra 在三个 OpenCode 档位上 RA 都最高，即使自动清单分更低；多轮玩家反馈也胜过由自动报告引导的奖励式自我改进。清单分和人类评分之间的系统性偏差，值得直接搬进内部试玩流程：自动代理和玩家的判断在同一个方向上稳定地不一致。2026-12-07 核查：Hugging Face 113 个赞；仓库 140 star、2 fork、0 个未关闭 issue，最后推送 2026-12-03；项目主页可访问。

### 10. 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities

- **推荐度：** SS（强烈推荐）
- **链接：** [arXiv](https://arxiv.org/abs/2612.01413) / [Hugging Face](https://huggingface.co/papers/2612.01413)
- **念力宅的话:** 游戏生产是条流水线，只给最终构建打分的基准说不出是哪一段坏了。这个基准把工作拆成白盒构建、独立资产生成、带迭代的试玩三段，既给每一段打分，也以整合后的完整游戏作为最终目标。结论和工作室看到的一致：参考一致性普遍偏弱，白盒质量在不同模型之间差别很大，而一套很强的独立资产并不能活着走进可玩版本。最后这条是排期时该记住的。生成式资产工具已经足够填满一个库，真正没解决的是让这个库在同一个构建里跑起来的胶水活。分阶段诊断，才是一个想指导工具链而不是只给模型排名的基准该有的形状。2026-12-07 核查：Hugging Face 59 个赞；未关联仓库或项目主页。

### 11. Time to Ground: Can GUI Grounding Match Human Efficiency?

- **推荐度：** SS（强烈推荐）
- **链接：** [arXiv](https://arxiv.org/abs/2611.41659) / [Hugging Face](https://huggingface.co/papers/2611.41659) / [GitHub](https://github.com/DANG-ai/ScreenSpot-Efficiency-Code) / [项目主页](https://dang-ai.github.io/ScreenSpot-Efficiency/)
- **念力宅的话:** 定位准确率是常见的头条数字，它把达到这个准确率的代价藏了起来。ScreenSpot-Efficiency 从真实屏幕录像里取了 9,160 个任务，覆盖 36 类场景，每个任务都标注了专家完成时间；H-GATE 指标按逐任务参考同时衡量准确率和时延。评测横跨五个基准、七种 GPU、14 个模型家族、38 个模型、87 种推理配置。简单目标上 agent 已经接近人类效率，小目标、拥挤界面、以及有硬性响应时限的任务上明显落后。扩展推理和缩放通常会拉低效率，适度削减视觉 token 对部分模型有帮助，砍得太狠则直接伤准确率。最实用的发现是最快模型随硬件变化，在一个 GPU 上调好的 UI agent 不会把它的时延画像带到另一张卡上。菜单、背包、建造队列，恰好就是小目标加时限的那类场景。2026-12-07 核查：Hugging Face 282 个赞；仓库 38 star、1 fork、0 个未关闭 issue，最后推送 2026-12-03；项目主页可访问。

### 12. Nostos: Towards Place Permanence in Interactive World Generation

- **推荐度：** A（值得一读）
- **链接：** [arXiv](https://arxiv.org/abs/2612.04759) / [Hugging Face](https://huggingface.co/papers/2612.04759) / [GitHub](https://github.com/BinCVER/nostos) / [项目主页](https://bincver.github.io/nostos)
- **念力宅的话:** 带着完整终身 KV cache 的流式世界模型照样会弄丢一个房间，因为过去的 token 仍然贴在产生它的那个机位上。Nostos 用视图对齐的投影记忆处理这件事：每段按 3D 视锥重叠检索近期和长间隔的历史视图，把它们变换到当前机位再重新编码，并带上因果可靠性线索。一个在历史前缀上训练的读取器用静态表面先验和空槽交叉注意力保住背景结构，同时让角色继续动；只对高噪声去噪步做条件，既锚住粗粒度布局，又不让单目变换误差糊掉细节。代价是在冻结骨干上增加 0.115% 的可训练参数，KV cache 不动。第三人称游戏回环里的重访背景 PSNR 从 10.78 提到 16.46 dB，CARLA 里从 8.55 提到 14.46 dB，第一人称留出终点的 PSNR 从 9.72 提到 13.67。场所恒常性是演示片段和可行走关卡之间的那条线，小适配器是它能落地的形态。2026-12-07 核查：Hugging Face 2 个赞；仓库 5 star、0 fork、1 个未关闭 issue，最后推送 2026-12-04；项目主页可访问。

## 参考链接

- Lumine 2 arXiv: https://arxiv.org/abs/2612.02332
- Lumine 2 Hugging Face 页面: https://huggingface.co/papers/2612.02332
- Lumine 2 GitHub: https://github.com/LumineResearch/Lumine2
- Lumine 2 项目主页: https://www.lumine2-ai.org/
- ZETA arXiv: https://arxiv.org/abs/2611.36517
- ZETA Hugging Face 页面: https://huggingface.co/papers/2611.36517
- ZETA GitHub: https://github.com/OpenMOSS/MOSS-ZETA
- ZETA 项目主页: https://openmoss.ai/MOSS-ZETA/
- WBench-Long arXiv: https://arxiv.org/abs/2612.05396
- WBench-Long Hugging Face 页面: https://huggingface.co/papers/2612.05396
- WBench-Long GitHub: https://github.com/meituan-longcat/WBench-Long
- WBench-Long 项目主页: https://meituan-longcat.github.io/WBench/long/
- Freehand arXiv: https://arxiv.org/abs/2612.02442
- Freehand Hugging Face 页面: https://huggingface.co/papers/2612.02442
- Freehand GitHub: https://github.com/microsoft/FreeHand
- Freehand 项目主页: https://microsoft.github.io/FreeHand/
- PokéWorld arXiv: https://arxiv.org/abs/2612.07628
- PokéWorld Hugging Face 页面: https://huggingface.co/papers/2612.07628
- PokéWorld GitHub: https://github.com/SNU-VGILab/pokeworld
- PokéWorld 项目主页: https://sisyphm.com/pokeworld-page/
- PuzzleMixEscape arXiv: https://arxiv.org/abs/2612.00725
- PuzzleMixEscape Hugging Face 页面: https://huggingface.co/papers/2612.00725
- PuzzleMixEscape GitHub: https://github.com/r1234chen/PuzzleMixEscape
- PuzzleMixEscape 项目主页: https://r1234chen.github.io/PuzzleMixEscape/
- GameStation arXiv: https://arxiv.org/abs/2612.05164
- GameStation Hugging Face 页面: https://huggingface.co/papers/2612.05164
- GameStation GitHub: https://github.com/xrose3159/GameStation
- GameStation 项目主页: https://xrose3159.github.io/GameStation/
- GameSWE arXiv: https://arxiv.org/abs/2611.39516
- GameSWE Hugging Face 页面: https://huggingface.co/papers/2611.39516
- GameSWE GitHub: https://github.com/Touchstone-AI-Lab/Game-SWE
- GameSWE 项目主页: https://touchstone-ai-lab.github.io/bench/game-swe/
- AAAWorld arXiv: https://arxiv.org/abs/2611.38800
- AAAWorld Hugging Face 页面: https://huggingface.co/papers/2611.38800
- AAAWorld GitHub: https://github.com/InfRec-Cardinal/AAAWorld
- AAAWorld 项目主页: https://bench.cardinal-agi.com/aaaworld
- 3AGameFactory-GameBench arXiv: https://arxiv.org/abs/2612.01413
- 3AGameFactory-GameBench Hugging Face 页面: https://huggingface.co/papers/2612.01413
- Time to Ground arXiv: https://arxiv.org/abs/2611.41659
- Time to Ground Hugging Face 页面: https://huggingface.co/papers/2611.41659
- Time to Ground GitHub: https://github.com/DANG-ai/ScreenSpot-Efficiency-Code
- Time to Ground 项目主页: https://dang-ai.github.io/ScreenSpot-Efficiency/
- Nostos arXiv: https://arxiv.org/abs/2612.04759
- Nostos Hugging Face 页面: https://huggingface.co/papers/2612.04759
- Nostos GitHub: https://github.com/BinCVER/nostos
- Nostos 项目主页: https://bincver.github.io/nostos
