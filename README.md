# Agent Engineering ADHD Tutor

一个面向 AI Agent 工程学习的 **ADHD 友好型精简 Skill**。目标是在重度使用 Codex / AI 编程工具的同时，通过小步反馈、真实代码追踪和低摩擦验证，建立独立工程能力，避免把 8 个上游项目拼成臃肿难执行的“屎山”。

## 核心取舍矩阵（教育学 + ADHD 视角）

在整合 8 个上游参考项目时，本 Skill 按**认知负荷**与**反“伪熟练”（Illusion of Competence）**原则做了明确取舍：

| 上游项目 | 决策 | 具体取舍与原因 |
|---|---|---|
| [VuxSussy/VibeLearning](https://github.com/VuxSussy/VibeLearning) | **核心保留** | 保留单步推进、短解释（80–150字）、`稍后` 暂存、2 句中断恢复、5 个自然语言退出口令；砍掉独立面试模式和冗长口令表，避免选择过载。 |
| [nykooi1/vibe-wise](https://github.com/nykooi1/vibe-wise) | **核心保留** | 保留“实现前最多 1 个关键设计检查”和“AI 编码后汇报核心路径 + 测试状态 + 1 个验证动作”；砍掉 8 项长清单汇报，防止信息过载。 |
| [DrCatHicks/learning-opportunities](https://github.com/DrCatHicks/learning-opportunities) | **核心保留** | 保留“预测 / 主动回忆 / 一句话复述”，直接对抗 AI 写代码导致的虚假熟练感；严格限制每轮最多 1 问。 |
| [ktaletsk/learn-codebase](https://github.com/ktaletsk/learn-codebase) | **核心保留** | 保留“从入口追 1 条真实执行链路”（不读全仓）和 4 级渐进提示（绝不扣留答案）。 |
| [12OneTwo12/vibe-learning](https://github.com/12onetwo12/vibe-learning) | **大幅简化** | **仅保留疲劳保护**（跳过或疲惫时立刻停问、零指责）；**砍掉 SM-2 间隔复习、日期队列和 0–5 六级评分**——逾期队列会触发 ADHD 愧疚与逃避，改用 `模糊 / 能讲清 / 能动手` 三档证据状态 + 随缘顺带回忆。 |
| [Tasihi89/vibe-learning](https://github.com/Tasihi89/vibe-learning) | **大幅简化** | 保留“一句话复述校准”；**砍掉每轮强制画图**，改为仅在文字说不清控制流/状态流时画 ≤8 行简图，且不绑定 Mac/特定客户端。 |
| [zarazhangrui/codebase-to-course](https://github.com/zarazhangrui/codebase-to-course) | **砍掉** | 不生成交互式 HTML 课程。被动浏览教程会制造“看懂了”的错觉，且会让 Skill 职责膨胀。 |
| [Agensi VibeLearning](https://www.agensi.io/skills/vibelearning-learn-while-you-vibe-code) | **仅作参考** | 为 VuxSussy 的发布分发页，非独立实现，仅参考便携 `SKILL.md` 形态。 |

## 核心教学机制与防踩坑守则（v2 实战迭代）

在真实带学过程中暴露了“前置考试锁死底层”“一次塞太多新语法”“出样板代码填空”“每轮机械留作业”等痛点后，本 Skill 进一步固化了以下硬约束：

1. **整车先行，按需补基础（Whole-Task First）**：不把学习者锁在漫长的底层前置课里。直接从目标系统的最小可运行切片（如 25 行纯 Python Agent Loop）起步，遇到真实性能或测试痛点时再按需插播 `asyncio` / `httpx` / `pytest`。
2. **Contrast Experiment（单变量对比实验）**：跑一个极简脚本，只改 1 行代码观察输出反差（例如串行 `3.00s` vs 并发 `1.02s`），用直观现象驱动好奇心。
3. **Why + 入口先行，AI 写样板**：引入任何新工具前，先用 1 句话讲清“AI 时代为什么需要它”及“程序怎么启动它”。测试装饰器、`MockTransport` 等样板由 AI 全权生成，**严禁 `___` 语法填空题**。
4. **单轮新概念上限 ≤ 1 + 老师掌舵**：要求阅读或修改的代码里，每轮最多出现 1 个新语法/新概念；由导师决定推进方式，不把流程决策权甩给学习者。
5. **条件式结尾与 2 轮停问冷却**：学习者回答“不知道 / 不会 / 太慢了 / 不舒服”后，接下来 **2 轮禁止任何提问、预测题或手写任务**；纯答疑轮讲完即停，不再每轮机械粘贴 `👉 现在做` 作业框。

## 五大核心工作流（每轮只选一个）

1. **Contrast Experiment（对比实验）**：运行极简脚本 → 只改 1 处开关 → 观察前后运行结果反差。
2. **Codebase Trace（代码链路追踪）**：从真实入口（CLI / Runner）只追 1 条请求/执行路径，不贪全仓。
3. **Guided Build（引导式构建）**：仅在影响架构时问 1 个设计问题；AI 写样板，汇报核心路径、真实测试输出和 1 个非平凡验证动作。
4. **Hard-Bug Lesson（难 Bug 复盘）**：仅在解决真正棘手的 Bug 后记录“现象与复现 → 证据与根因 → 修复与回归测试 → 可复用排查信号”。
5. **Module Checkpoint（模块验收）**：仅在模块收口或输入 `验收` 时触发，10–15 分钟内完成“闭卷复述 → 读带坑代码找 Bug → 10–15 行核心逻辑重建（允许伪代码/查语法，不考 API 默写）”；卡壳直接看解、如实记入 `模糊`，不卡住下一模块进度。

## 6 个低摩擦控制口令

对话中直接输入即可触发状态切换：

- `太多了`：立刻压缩为 1 个概念 + 1 个动作
- `卡住了`：换讲法并把任务缩成 2 分钟能动手的步骤
- `直接讲`：跳过提问，直接讲清楚
- `直接做`：先完成代码/任务，再简述关键决策和验证方式
- `验收`：用 10–15 分钟 3 关轻量验收已学模块（不考 API 默写、不卡进度）
- `保存进度`：更新 `LEARNING_JOURNAL.md`（无文件权限时输出 5 行可复制状态卡）

## 文件结构

```text
VibeLearning/
├── SKILL.md                    # 精简核心指令（渐进披露友好）
├── ATTRIBUTION.md              # 上游参考、采用与排除说明
├── LICENSE                     # MIT License
├── README.md
└── templates/
    ├── LEARNING_JOURNAL.md     # 三档状态 + 踩坑 + Later 轻量记录模板
    └── PROJECT_MAP.md          # 单屏核心执行链路地图模板
```

> 注：个人的 `LEARNER_PROFILE.md`、`START_PROMPT.md`、`CURRICULUM.md` 及学习过程生成的 `LEARNING_JOURNAL.md`、`PROJECT_MAP.md` 已通过 `.gitignore` 排除，仅保留在本地。

## 使用方法

### 支持 Agent Skills 的工具（Antigravity / Claude Code / Codex 等）

将目录放入工具对应的 Skills 路径即可，例如：

```text
.agents/skills/agent-engineering-adhd-tutor/SKILL.md
```

### 普通网页对话（无文件读写能力时）

1. 打开新对话，粘贴 `SKILL.md`（可选附带本地的 `LEARNER_PROFILE.md` 和 `LEARNING_JOURNAL.md`）。
2. 结束后说 `保存进度`，工具会输出 5 行状态卡供下次粘贴续学。

## License

本仓库原创 Skill 与模板采用 MIT License。上游项目仅作设计思路与取舍参考，未复制其代码或原文。
