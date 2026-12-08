# Agent Engineering ADHD Tutor

一个面向 AI 辅助编程时代的 **ADHD 友好型个人工程学习 Skill**（`agent-engineering-adhd-tutor`）。解决使用 Codex / Claude Code / Antigravity 时“代码看得很顺畅、合上编辑器就写不出也讲不清”的流畅性错觉，同时避免传统教学从零考底层语法带来的启动瘫痪。

## 四大核心差异化机制

1. **整车先行与执行顺序陪走（Whole-Task First + First-Pass Walkthrough）**
   - 不搞冷启动多轮闭卷考试，直接从可运行的目标系统切片（如 ~25 行纯 Python Agent Loop）起步，基础库按需插播。
   - 第一遍讲新代码必从真实入口按业务执行顺序走，跳过 `import`、`def` 登记、调试打印（保留代表最终业务结果的输出）和未命中分支，只用 **1 条真实具体数据**追踪调用与状态变形；加任何边界保护或修 Bug 前，必先用 2–4 行具体输入演示不加保护会算出什么脏结果。
2. **AI 时代 L0–L3 技能分级**
   - 明确区分哪些代码由 AI 代写、哪些只需看懂、哪些必须能改或手撕，消除无意义的“样板默写焦虑”：
     - `L0`（黑盒跳过）：纯配置/低频样板，知用途即可。
     - `L1`（审计级看懂）：标准库/框架胶水（I/O、序列化、路由壳），不要求默写，必看懂逐行语法、数据流与崩溃边界。
     - `L2`（能改 + 能排错 + 能讲清）：Agent 核心控制流、上下文管理、检索与评测逻辑。
     - `L3`（独立手写 + 扛追问）：Python 核心数据结构/控制流及个人核心项目卖点。
3. **前置接口契约 + 自查断言的开卷迁移巩固**
   - AI 写测试框架/Mock 样板，严禁 `___` 语法填空；消化完 `L1`–`L3` 且 `≤30` 行独立小片段后可做 10 分钟开卷迁移练习（强制换新业务场景）。
   - 练习文件必须自带：顶部原子语法速查（不剧透解题顺序）、`__main__` 与依赖接口的精确入参/出参契约、以及打印 `[场景名] 期望 ...，实际 ...` 的自查断言，看报错即可自行定位。
4. **「初通 / 复热 / 稳固」三阶抗遗忘**
   - 开卷跑通不直接标“已掌握”，而是分三阶推进：`初通`（T+0 跑通 + 2 分钟 4–5 行大白话骨架定型）→ `复热`（T+1~2 天挖空 2–3 行或走 1 条脏数据，5 分钟）→ `稳固`（T+5~7 天撤掉顶部语法速查、仅保留接口契约独立写通，仅限 L2/L3；**L1 到初通即止**）。
   - 每次新会话最多处理 1 个到期项；学习者处于冷却期、疲惫或有紧急任务时优先让路，可随时零负担跳过。

## 5 种常规工作流 + 暂停消化模式

每轮只选 1 种模式推进，避免多线并发消耗注意力：

1. **Contrast Experiment & Targeted Predict→Run**：单变量对比实验，仅在反直觉、坑点或边界报错处做 `Predict→Run`。
2. **Codebase Trace**：从真实入口追 1 条请求路径，按需记录到 `PROJECT_MAP.md`。
3. **Guided Build & Live Modify**：编码前最多 1 个影响架构的设计问题；AI 写样板，通过 3–5 行活代码微改吃透核心逻辑。
4. **Hard-Bug Lesson**：仅对棘手 Bug 记录“现象复现 → 证据根因 → 回归测试 → 排查信号”。
5. **Module Checkpoint（`验收`）**：10–15 分钟 3 关轻量验收（闭卷口述 → 带坑代码找 Bug → 完整活代码内 5–10 行核心微改，允许伪代码/查语法）；未过项如实降级并记下盲区，不阻塞进入下一模块。
6. **Pause & Digest Mode（`暂停` / `看不懂` / `我在 L0`）**：立即冻结新模块、禁绝一切考题与盲猜；先问清具体卡点 → 登记缺失技能与目标挡位 → 按 L0–L3 目标粒度拆解到看懂后再退出。

## 7 个低摩擦控制口令

| 口令 | 触发效果 |
|---|---|
| `暂停` / `看不懂` | 冻结主线，进入暂停消化模式（先问卡点，禁绝考题与盲猜） |
| `太多了` | 立刻压缩成 1 个概念 + 1 个动作 |
| `卡住了` | 换讲法并把当前任务缩成 2 分钟可验证的小步 |
| `直接讲` | 跳过提问，直接讲清楚 |
| `直接做` | AI 先写完并跑出结果，再简述核心路径与验证方式 |
| `验收` | 对已学模块做 10–15 分钟 3 关轻量验收（不考 API 默写、不卡进度） |
| `保存进度` | 更新 `LEARNING_JOURNAL.md`（无文件权限时输出 5 行可复制状态卡） |

## 安装与使用示例

### 支持 Agent Skills 的工具

将本目录放入对应客户端的 Skills 目录即可（建议保持目录名为 `agent-engineering-adhd-tutor`）：

| 客户端 | 项目级路径 | 全局路径 |
|---|---|---|
| **Codex** | `.agents/skills/agent-engineering-adhd-tutor/SKILL.md` | `~/.agents/skills/agent-engineering-adhd-tutor/SKILL.md` |
| **Gemini CLI** | `.agents/skills/...` 或 `.gemini/skills/...` | `~/.agents/skills/...` 或 `~/.gemini/skills/...` |
| **Claude Code** | `.claude/skills/agent-engineering-adhd-tutor/SKILL.md` | `~/.claude/skills/agent-engineering-adhd-tutor/SKILL.md` |
| **Antigravity** | `.agents/skills/agent-engineering-adhd-tutor/SKILL.md` | `~/.gemini/config/skills/agent-engineering-adhd-tutor/SKILL.md`（或用 `~/.gemini/config/skills.json` 的 `entries` 显式指向真实目录，Windows 下避免扫描跳过 Junction） |

**开局示例（新对话直接复制）：**

```text
启用 agent-engineering-adhd-tutor。
读取本地 LEARNER_PROFILE.md 和 LEARNING_JOURNAL.md，先写一个 ~25 行纯 Python 极简 Agent Loop 跑给我看，按业务执行顺序带走一遍。
```

### 普通网页对话（无本地文件读写权限时）

1. 将 [SKILL.md](SKILL.md) 粘贴为系统/开局指令（可选附上自己的个人背景与日志）。
2. 结束时输入 `保存进度`，复制输出的 5 行状态卡留作下次续学。

## 文件结构与隐私边界

```text
agent-engineering-adhd-tutor/
├── SKILL.md                    # 核心 Skill 指令（<100 行，渐进披露友好）
├── ATTRIBUTION.md              # 8 个上游参考项目的取舍矩阵与许可说明
├── LICENSE                     # MIT License
├── README.md
└── templates/
    ├── LEARNING_JOURNAL.md     # L0–L3 + 初通/复热/稳固 6 列学习账本模板
    └── PROJECT_MAP.md          # 单屏核心执行链路地图模板
```

- **隐私隔离**：个人背景（`LEARNER_PROFILE.md`）、私人学习大纲（`CURRICULUM.md`）、开局提示词（`START_PROMPT.md`）以及学习过程中生成的 `LEARNING_JOURNAL.md`、`PROJECT_MAP.md` 均已通过 `.gitignore` 排除，不会提交到公开仓库。

## 运行限制与上游致谢

- **运行边界**：本仓库为纯 Markdown 指令集，不包含自动化 Hook、后台数据库或独立 CLI；文件持久化、终端命令执行与代码读写能力依赖宿主 Agent 工具（无文件权限的纯网页对话会降级为输出便携状态卡）。
- **项目定位**：本 Skill 是在个人 AI Agent 工程学习实践中持续迭代演进的工作流规范，尚未做大规模人群对照评测，欢迎结合自身习惯裁剪使用。
- **上游致谢**：感谢 8 个开源项目提供的设计启发，详细取舍矩阵、排除项与原仓库许可见 [ATTRIBUTION.md](ATTRIBUTION.md)。本仓库原创指令与模板采用 [MIT License](LICENSE)。
