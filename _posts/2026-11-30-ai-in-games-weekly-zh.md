---
title: "念力宅的游戏AI周报：2026-11-30"
date: 2026-11-30
author: VibOtaku
tags: ai agents game-ai newsletter
lang: zh
translation_key: ai-in-games-weekly-2026-11-30
---

**2026-11-23 - 2026-11-30**

## 本周精彩研究

- 游戏主循环正在围绕"产物"重写。AutoPILOT 允许一次模型调用装载一个开环宏，或者直接写一个闭环控制器；Coding4Games 把合成出来的程序冻结起来，测试阶段不再做推理；GameDojo 用 600 小时重构出来的 Boss 战数据训练了一个 4B 策略。
- 交互式世界模型开始按"整段会话"评分。LongWM-Bench 做 60 到 180 秒的 rollout，带延迟重访，结果发现外观一致性几乎相同的两个模型，在"是否记得那个房间"上可以差很远。
- 渲染器的记忆开始用几何来索引。MemoRenderer 把不断增长的历史换成按实例组织的记忆库，用引擎提供的世界坐标与规范坐标做寻址。
- Agent 评测正在把"知道"和"做到"分开。ICLWorld 里 agent 能答对 98% 的机器人规则题，却只完成 20% 的对应任务；WorldLeague 里 VLM 答对了最后一道问题，仍然在 71.8% 的回合里进度分为零。
- 3D 资产工具链正在转向"程序"。Agent 写的是参数化骨架和动作程序，而非一段姿态序列；MeshAxiom 按指定面数生成低模，agent 可以检查、修复、复用。

## 推荐阅读

| 文章 | 推荐度 | 重点 |
| --- | --- | --- |
| AutoPILOT: A Visual Agent Harness for Real-Time Gameplay | SSS | 一次调用可以只发一个动作、启动一个宏，或者写一个不需要后续调用的控制器；实时成功率 68.6%，VISTA 为 38.3%。 |
| 3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets | SSS | Agent 写紧凑的骨架与动作程序，确定性执行器完成绑定、IK 与几何修正，在六类形态上评测。 |
| LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction | SSS | 300 个任务、60 到 180 秒 rollout、六类轨迹；12 个世界模型显示重访保持率与外观一致性并不同步。 |
| WorldLeague: Benchmarking Physical Agency | SS | 60 个仿真任务按轨迹进度计分而非按答案；13 个系统里最好的一套完成 13 个目标，平均交互分 28.58/100。 |
| Coding4Games: Can Modern Coding Agents Play Modern Video Games? | SS | 编码 agent 在 15 款游戏上开发独立程序，冻结后无推理测试；最好的程序在 13 款上胜过最强 GUI 基线。 |
| GameDojo: Benchmarking Real-Time Interactive Agents in Video Games | SS | 20 款游戏、120 场 Boss 战、600 小时轨迹，用这些数据训出的 4B 策略在实时场景下追平前沿模型。 |
| ShowNow: Fine-Grained Speculative Streaming for Responsive World Models | SS | 播放期间预生成 8 个未来分支，ViZDoom 上输入到显示的时延中位数从 620 ms 降到 208 ms，单张 H100 跑 480p/16fps。 |
| ICLWorld: Benchmarking In-Context Learning of Agents from Digital to Physical Worlds | SS | 30 个环境、160 个反直觉规则任务：电脑操作成功率 82%，机器人操作 27%；知道规则 98%，做到 20%。 |
| Playfulness as Feedback for Agentic Game Development | SS | 把试玩诊断出的问题转化为新的玩法目标；GameCraft-Bench 上得 60.05，初始化后为 50.81。 |
| MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory | A | 世界坐标与实例规范坐标给代码一个表面地址去做检索；去重后的记忆库替代无界的历史搜索。 |
| MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds | A | 按目标面数生成低模，训练集为 60 万个 Unreal 资产，4K 面数下单张 H200 中位耗时 6.7 秒。 |

## 文章小记

### 1. AutoPILOT: A Visual Agent Harness for Real-Time Gameplay

- **推荐度：** SSS（必读）
- **链接：** [arXiv](https://arxiv.org/abs/2611.28202) / [Hugging Face](https://huggingface.co/papers/2611.28202) / [项目主页](https://autopilot-harness.github.io/)
- **念力宅的话:** 多数游戏 agent 的工作在优化模型看到什么、记住什么。AutoPILOT 改的是 harness 的第三块：一次模型调用如何随时间变成动作。在一次调用里，模型可以发一个原始动作，启动一个开环宏，或者写一个闭环控制器，由它自己读屏幕、持续操作，直到交还控制权。最后这个选项相当于当场蒸馏出一个策略，运行期间不再花 token。在同样的预算下配 GPT-6.1 Sol，AutoPILOT 的实时成功率是 68.6%，VISTA 是 38.3%；在 GameWorld 上实时保持 80.0%，而 VISTA 从 84.1% 掉到 42.9%；达到 VISTA 最终成功率只需要五分之一的 API 成本。评测用的 AFK-Bench 收录 120 款浏览器游戏，并按"游戏如何对待不操作"分组，这对一个把时钟交出去的 harness 来说正是合适的切分维度。需要警惕的失败模式是：一次写成、之后一直自信地执行错误策略的控制器。2026-11-30 核查：Hugging Face 36 个赞；无关联仓库；项目主页可访问。

### 2. 3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets

- **推荐度：** SSS（必读）
- **链接：** [arXiv](https://arxiv.org/abs/2611.30013) / [Hugging Face](https://huggingface.co/papers/2611.30013) / [GitHub](https://github.com/OpenDCAI/GameFactory-3A)
- **念力宅的话:** 绑定是悄悄吃掉外包资产预算的那一步，也是大多数生成式管线直接跳过的那一步。这篇比较了三种给任意网格做动画的路线：专用动作生成、先生成视频再做动作恢复、直接由 agent 驱动生成。三者在 DivDynBench 上评测，覆盖六个形态类别，指令要求多个身体部件配合，并带有明确的时间、角度、重复次数和轨迹约束。作者最终选择 agent 驱动路线：agent 写紧凑的参数化骨架与动作程序，确定性执行器负责绑定、运动学求解和几何修正。程序让约束语言对动画师可读，让求解器负责 IK，也压低了生成负担，这正是量产规模下跨形态绑定可行的原因。视频再恢复会丢掉约束词汇，直接生成姿态会丢掉可复现性。该仓库承接了 GameFactory 的血统，现有 1,472 star、156 fork、11 个未关闭 issue，读代码前值得先看发布说明。2026-11-30 核查：Hugging Face 62 个赞；仓库最后推送 2026-11-24；未提供项目主页。

### 3. LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction

- **推荐度：** SSS（必读）
- **链接：** [arXiv](https://arxiv.org/abs/2611.36088) / [Hugging Face](https://huggingface.co/papers/2611.36088) / [GitHub](https://github.com/NJU-LINK/LongWM-Bench)
- **念力宅的话:** 一段十秒的片子说明不了交互世界能不能撑住。LongWM-Bench 设了 300 个任务，目标 rollout 时长 60 到 180 秒，包含反复切换操作和围绕延迟重访、重复重访设计的六类轨迹。评分把自动的视觉与运动测量和逐场景检查表结合起来，覆盖画质、时序一致性、重访保持、物理与因果有效性、以及镜头对操作的响应。在 12 个交互式世界模型上，外观一致性接近的模型在重访保持上差得很多，镜头响应准确的模型也会同时在物理有效性上偏弱。场景演化的连贯性是共同的短板。对工作室来说，60 到 180 秒大致是一个任务段，它分开的这三个维度恰好是玩家会抱怨的：房间还是不是那个房间、墙会不会挡住我、镜头跟不跟手。逐场景检查表的设计值得直接搬进内部试玩。2026-11-30 核查：Hugging Face 57 个赞；仓库 7 star、0 fork、0 未关闭 issue，最后推送 2026-11-30。

### 4. WorldLeague: Benchmarking Physical Agency

- **推荐度：** SS（强烈推荐）
- **链接：** [arXiv](https://arxiv.org/abs/2611.30989) / [Hugging Face](https://huggingface.co/papers/2611.30989) / [GitHub](https://github.com/xyangzhou/WorldLeague) / [项目主页](https://xyangzhou.github.io/WorldLeague/)
- **念力宅的话:** 最该记住的数字是 71.8%：这些回合里视觉语言模型答对了最后一道问题，交互分却是零，因为它的轨迹没有带来任何可测量的进展。基准包含 60 个仿真机器人任务，分三类（探索并收集证据、整理物体、适应变化后的世界），进度从轨迹而不是答案里算，成功率与交互分合成一份"物理能动性画像"。VLM 通过统一控制接口选择目标与运动，VLA 与世界动作模型使用各自的原生控制，13 个异构系统因此可以放在一起比。Claude Fable 5.2 完成 60 个目标中的 13 个，平均交互分最高，28.58/100。对游戏 agent 来说这是对的度量形状：部分进展和规则遵从是两列独立的指标，而我们自己搭的基准大多只检查第二列。2026-11-30 核查：Hugging Face 88 个赞；仓库 24 star、0 fork、0 未关闭 issue，最后推送 2026-11-29；项目主页可访问。

### 5. Coding4Games: Can Modern Coding Agents Play Modern Video Games?

- **推荐度：** SS（强烈推荐）
- **链接：** [arXiv](https://arxiv.org/abs/2611.31974) / [Hugging Face](https://huggingface.co/papers/2611.31974) / [GitHub](https://github.com/GVCLab/Coding4Games) / [项目主页](https://coding4game.github.io/)
- **念力宅的话:** 每个 computer-use 基准都把模型留在循环里，并且每帧为此付费。Coding4Games 问的是另一半：编码 agent 能不能用标准玩家接口和沙盒，开发出一个能自己玩的独立程序？开发与测试刻意分开，选中的程序被冻结，评测阶段完全没有语言模型推理。15 款现代游戏里，每款最好的程序在 13 款上超过最强 GUI 基线、1 款打平，而人类玩家在 10 款上超过所有 agent。论文还报告了开发预算如何影响结果，这是制作人真正需要的数字，因为成本从逐帧推理挪到了工程时间。编译出来的策略能与逐帧推理的 agent 打平、同时仍落后人类，这就是当下的真实水位。2026-11-30 核查：Hugging Face 15 个赞；仓库 22 star、0 fork、1 个未关闭 issue，最后推送 2026-11-25；项目主页可访问。

### 6. GameDojo: Benchmarking Real-Time Interactive Agents in Video Games

- **推荐度：** SS（强烈推荐）
- **链接：** [arXiv](https://arxiv.org/abs/2611.30771) / [Hugging Face](https://huggingface.co/papers/2611.30771) / [GitHub](https://github.com/THUSI-Lab/GameDojo) / [项目主页](https://gamedojo-benchmark.github.io/)
- **念力宅的话:** 有意思的工程在构建方法上。编码 agent 重构了 20 款游戏并写出游戏脚本，由此得到 120 场条件可控的 Boss 战，以及 GameDojo-Data 里 600 小时的轨迹。一旦这些战斗进入实时，前沿模型就开始吃力，这是本周反复出现的发现。用这批数据训练后，GameDojo-4B 达到前沿水平，实时表现最强；作者还报告多场联合训练对单场有帮助，学到的策略可以跨 Boss 迁移。600 小时数据训出的 4B 模型追平前沿，说明游戏 agent 的瓶颈是交互数据而不是参数量，而工作室的硬盘里本来就躺着大量对局记录。那条把游戏变成可脚本化基准的重构流水线，可以直接拿来做内部回归测试。2026-11-30 核查：Hugging Face 11 个赞；仓库 23 star、1 fork、1 个未关闭 issue，最后推送 2026-11-30；项目主页可访问。

### 7. ShowNow: Fine-Grained Speculative Streaming for Responsive World Models

- **推荐度：** SS（强烈推荐）
- **链接：** [arXiv](https://arxiv.org/abs/2611.34693) / [Hugging Face](https://huggingface.co/papers/2611.34693) / [GitHub](https://github.com/showlab/ShowNow)
- **念力宅的话:** 吞吐和响应性是两个问题，流式渲染器一直在优化第一个。ShowNow 把播放期间的算力用来在输入到达前准备动作条件下的未来，用单步潜变量提交让决策可以更频繁，并从共享历史树里预备一到八个分支。单张 H100 上 5B 模型跑 480p、16 fps、八个预备分支。在 ViZDoom 上，完整部署把输入到显示的时延中位数从 620 ms 降到 208 ms（对照是原生分块的 SolarWM-FT），重启时的空转帧从 1.56% 降到 0.09%。论文把代价写得很直白：预备分支会损失一部分画质和长程一致性。208 ms 对射击游戏仍然偏慢，对策略或回合制可以接受，所以这个数字应该读成时延阶梯上的一级，而非已经解决的问题。2026-11-30 核查：Hugging Face 25 个赞；仓库 12 star、0 fork、2 个未关闭 issue，最后推送 2026-11-26。

### 8. ICLWorld: Benchmarking In-Context Learning of Agents from Digital to Physical Worlds

- **推荐度：** SS（强烈推荐）
- **链接：** [arXiv](https://arxiv.org/abs/2611.32649) / [Hugging Face](https://huggingface.co/papers/2611.32649) / [GitHub](https://github.com/ICLWorld/ICLWorld) / [项目主页](https://iclworld.github.io)
- **念力宅的话:** 玩家靠三十秒的片段学会一个新机制，这个基准测的就是 agent 能不能同样做到。它包含 30 个环境、630 段共十余小时的演示视频，以及 160 个规则被刻意设计得反直觉、不读上下文就满足不了的任务。每个任务配三个版本的规则，以文本或视频给出，泛化分三级评，从复现一直到未见过的环境。六个前沿模型里，Claude Opus 5.5 和 GPT-6 Astra 在电脑操作上达到 82% 和 76%，在机器人操作上只有 27% 和 26%；去掉规则的控制组成功率最多 8%。要记住的一对数字是：GPT-6 Astra 答对 98% 的机器人规则题，完成任务 20%；在电脑操作上三种规则版本同时成功只有 38%，是单一版本成功率的一半。游戏是研究"会背规则"和"会按规则行动"之间差距最便宜的地方，因为演示视频本来就存在。2026-11-30 核查：Hugging Face 21 个赞；仓库 15 star、0 fork、0 未关闭 issue，最后推送 2026-11-25；项目主页可访问。

### 9. Playfulness as Feedback for Agentic Game Development

- **推荐度：** SS（强烈推荐）
- **链接：** [arXiv](https://arxiv.org/abs/2611.33457) / [Hugging Face](https://huggingface.co/papers/2611.33457) / [GitHub](https://github.com/showlab/Play2Evolve) / [项目主页](https://showlab.github.io/Play2Evolve/)
- **念力宅的话:** 能跑不等于好玩，这篇把补上这段差距的闭环搭了出来。Play2Evolve 分三段：按提示初始化；在精修阶段由 agent 试玩并诊断功能与视觉呈现上的问题；在演化阶段把诊断出的缺陷变成新的玩法与美术目标。资产由视频生成模型配合代码产出，这样它们能随游戏改动继续被编辑。GameCraft-Bench 上该框架得 60.05，初始化后是 50.81，Play2Code 是 52.46；人工整体质量评分 3.67，对照为 2.38 和 2.43。贡献在于闭环的形状而非某一段：设计师先修 bug，再把野心抬高，而第二步是多数 agent 管线漏掉的。评分停在量表中段也说明生成出来的游戏仍然合格但偏单薄，这与已经面世的 agent 自制游戏观感一致。2026-11-30 核查：Hugging Face 24 个赞；仓库 14 star、0 fork、2 个未关闭 issue，最后推送 2026-11-26；项目主页可访问。

### 10. MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory

- **推荐度：** A（值得一读）
- **链接：** [arXiv](https://arxiv.org/abs/2611.37359) / [Hugging Face](https://huggingface.co/papers/2611.37359) / [GitHub](https://github.com/DanTargaryen/MemoRenderer) / [项目主页](https://dantargaryen.github.io/memorenderer-project-page/)
- **念力宅的话:** 流式渲染器会忘掉离开画面的东西，上周的几篇用 token 预算去对抗这件事。MemoRenderer 改成按表面索引记忆。引擎提供的法线图与实例图约束场景结构，世界坐标图（WCM）和实例级规范坐标图（CCM）在视角变化与物体运动之间建立对应，代码再借这些坐标去检索历史 patch 作为条件。检索由身份驱动，一个持久的按实例组织的记忆库就能对观测去重、保存已完成分块的键值条目，并成为新分块唯一需要搜索的对象，检索开销不再随会话时长增长。CodeMemBench 在静态场景和动态代码驱动世界上测视觉记忆。对运行时团队来说，好处是这套机制不需要重训模型：几何提供地址，记忆库替代流水账。2026-11-30 核查：Hugging Face 16 个赞；仓库 5 star、0 fork、0 未关闭 issue，最后推送 2026-11-30；项目主页可访问。

### 11. MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds

- **推荐度：** A（值得一读）
- **链接：** [arXiv](https://arxiv.org/abs/2611.36484) / [Hugging Face](https://huggingface.co/papers/2611.36484) / [GitHub](https://github.com/AlayaLab/MeshAxiom) / [项目主页](https://alaya-lab.github.io/MeshAxiom/)
- **念力宅的话:** 要造世界的 agent 需要能用代码打开、清点、修改的资产，而图像生成器给出的百万面网格这三件事都做不了。MeshAxiom-Base 从单张图像加一个目标面数生成顶点与三角面，训练集是 60 万个面数不超过 20,000 的真实 Unreal 引擎资产。在 2K、4K、8K 三档目标面数下，把它与简化到 8K 的 TRELLIS、TRELLIS.2、Pixal3D 相比，Chamfer、Hausdorff、边距三项都更好，平均实际面数为 1,978、4,188、8,837，4K 档生成在单张 H200 上中位耗时 6.7 秒。在导出与装配测试里，agent 用低模输入比用稠密输入少花 2% 到 32% 的 token、少用 7% 到 76% 的时间；论文报告用这套栈做了 123 个资产、19 个装配和 12 个动画场景。面数预算是一个接口设计决定，也正是让生成资产可维护的那个决定。2026-11-30 核查：Hugging Face 13 个赞；仓库 45 star、2 fork、0 未关闭 issue，最后推送 2026-11-30；项目主页可访问；权重与推理代码公开。

## 参考链接

- AutoPILOT arXiv: https://arxiv.org/abs/2611.28202
- AutoPILOT Hugging Face 页面: https://huggingface.co/papers/2611.28202
- AutoPILOT 项目主页: https://autopilot-harness.github.io/
- 3AGameFactory-Motion arXiv: https://arxiv.org/abs/2611.30013
- 3AGameFactory-Motion Hugging Face 页面: https://huggingface.co/papers/2611.30013
- 3AGameFactory-Motion GitHub: https://github.com/OpenDCAI/GameFactory-3A
- LongWM-Bench arXiv: https://arxiv.org/abs/2611.36088
- LongWM-Bench Hugging Face 页面: https://huggingface.co/papers/2611.36088
- LongWM-Bench GitHub: https://github.com/NJU-LINK/LongWM-Bench
- WorldLeague arXiv: https://arxiv.org/abs/2611.30989
- WorldLeague Hugging Face 页面: https://huggingface.co/papers/2611.30989
- WorldLeague GitHub: https://github.com/xyangzhou/WorldLeague
- WorldLeague 项目主页: https://xyangzhou.github.io/WorldLeague/
- Coding4Games arXiv: https://arxiv.org/abs/2611.31974
- Coding4Games Hugging Face 页面: https://huggingface.co/papers/2611.31974
- Coding4Games GitHub: https://github.com/GVCLab/Coding4Games
- Coding4Games 项目主页: https://coding4game.github.io/
- GameDojo arXiv: https://arxiv.org/abs/2611.30771
- GameDojo Hugging Face 页面: https://huggingface.co/papers/2611.30771
- GameDojo GitHub: https://github.com/THUSI-Lab/GameDojo
- GameDojo 项目主页: https://gamedojo-benchmark.github.io/
- ShowNow arXiv: https://arxiv.org/abs/2611.34693
- ShowNow Hugging Face 页面: https://huggingface.co/papers/2611.34693
- ShowNow GitHub: https://github.com/showlab/ShowNow
- ICLWorld arXiv: https://arxiv.org/abs/2611.32649
- ICLWorld Hugging Face 页面: https://huggingface.co/papers/2611.32649
- ICLWorld GitHub: https://github.com/ICLWorld/ICLWorld
- ICLWorld 项目主页: https://iclworld.github.io
- Playfulness as Feedback arXiv: https://arxiv.org/abs/2611.33457
- Playfulness as Feedback Hugging Face 页面: https://huggingface.co/papers/2611.33457
- Playfulness as Feedback GitHub: https://github.com/showlab/Play2Evolve
- Playfulness as Feedback 项目主页: https://showlab.github.io/Play2Evolve/
- MemoRenderer arXiv: https://arxiv.org/abs/2611.37359
- MemoRenderer Hugging Face 页面: https://huggingface.co/papers/2611.37359
- MemoRenderer GitHub: https://github.com/DanTargaryen/MemoRenderer
- MemoRenderer 项目主页: https://dantargaryen.github.io/memorenderer-project-page/
- MeshAxiom arXiv: https://arxiv.org/abs/2611.36484
- MeshAxiom Hugging Face 页面: https://huggingface.co/papers/2611.36484
- MeshAxiom GitHub: https://github.com/AlayaLab/MeshAxiom
- MeshAxiom 项目主页: https://alaya-lab.github.io/MeshAxiom/
