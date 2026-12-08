# Attribution and Design References

This repository contains original instructions written for an ADHD-friendly AI Agent engineering tutor. It does not copy source code or prose from the projects below; it documents explicit pedagogical and ADHD-ergonomic trade-offs across their public designs.

## 核心取舍矩阵（教育学 + ADHD 视角）

在整合 8 个上游参考项目时，本 Skill 按**低认知负荷**与**反“伪熟练”（Illusion of Competence）**原则做了明确取舍：

| 上游项目 | 决策 | 具体取舍与原因 |
|---|---|---|
| [VuxSussy/VibeLearning](https://github.com/VuxSussy/VibeLearning) | **核心保留** | 保留单步推进、短解释（80–150 字）、`稍后` 暂存、2 句中断恢复、7 个低摩擦退出口令；砍掉独立面试模式和冗长口令表，避免选择过载。 |
| [nykooi1/vibe-wise](https://github.com/nykooi1/vibe-wise) | **核心保留** | 保留“实现前最多 1 个关键设计检查”和“AI 编码后汇报核心路径 + 测试状态 + 1 个验证动作”；砍掉 8 项长清单汇报，防止信息过载。 |
| [DrCatHicks/learning-opportunities](https://github.com/DrCatHicks/learning-opportunities) | **核心保留** | 保留“预测（Predict）/ 主动回忆 / 复述”，直接对抗 AI 写代码导致的流畅性错觉；限制每轮最多 1 问，Predict 仅用于坑点/边界。 |
| [ktaletsk/learn-codebase](https://github.com/ktaletsk/learn-codebase) | **核心保留** | 保留“从真实入口按执行顺序追 1 条链路”（不读全仓）和 4 级渐进提示（绝不扣留答案）。 |
| [12OneTwo12/vibe-learning](https://github.com/12onetwo12/vibe-learning) | **大幅简化** | **保留疲劳保护与轻量化复热理念**（跳过或疲惫时立刻停问、零指责）；**排除重型 SM-2 算法、制造愧疚的逾期队列与繁琐的六级评分**——改用 **L0–L3 挡位 + 初通 / 复热 / 稳固三阶**（每会话最多做 1 个到期项、L1 到初通即止、随时零负担跳过）。 |
| [Tasihi89/vibe-learning](https://github.com/Tasihi89/vibe-learning) | **大幅简化** | 保留“简洁复述校准”；**砍掉每轮强制画图**，改为仅在文字说不清控制流/状态流时画 ≤8 行简图，且不绑定 Mac 或特定客户端。 |
| [zarazhangrui/codebase-to-course](https://github.com/zarazhangrui/codebase-to-course) | **排除** | 不生成交互式 HTML 课程。被动浏览教程会制造“看懂了”的错觉，且会让 Skill 职责膨胀。 |
| [Agensi VibeLearning](https://www.agensi.io/skills/vibelearning-learn-while-you-vibe-code) | **仅作参考** | 为 VuxSussy 的发布分发页，非独立实现，仅参考便携 `SKILL.md` 形态。 |

## Adopted Core References

1. **VuxSussy/VibeLearning** — MIT  
   https://github.com/VuxSussy/VibeLearning  
   Adopted: single-step pacing, short turns, `稍后` parking lot, 2-sentence resume after interruption, and 7 low-friction escape hatches. Excluded: standalone interview mode and oversized command menus.

2. **nykooi1/vibe-wise** — MIT  
   https://github.com/nykooi1/vibe-wise  
   Adopted: learner-owned design decisions (capped at 1 question before coding) and concise post-implementation verification reports. Excluded: multi-round design interrogation and verbose diff checklists.

3. **DrCatHicks/learning-opportunities** — CC BY 4.0  
   https://github.com/DrCatHicks/learning-opportunities  
   Adopted: targeted prediction, active recall, and teach-back attached to real engineering tasks to counter the illusion of fluency. No source text or code is copied.

4. **ktaletsk/learn-codebase** — MIT  
   https://github.com/ktaletsk/learn-codebase  
   Adopted: entry-point-first execution tracing (one real path at a time) and 4-level graduated hints.

## Simplified or Excluded References

5. **12OneTwo12/vibe-learning** — MIT  
   https://github.com/12onetwo12/vibe-learning  
   Adopted: fatigue-aware cooldown (stop quizzing immediately without guilt) and spaced reactivation intent. Intentionally excluded: heavy SM-2 algorithm, guilt-inducing overdue queues, and six-level mastery tiers — replaced by **`L0–L3` skill tiers + `初通 / 复热 / 稳固` 3-stage mastery** (at most 1 due item per session, `L1` stops at `初通`, skip freely without guilt).

6. **Tasihi89/vibe-learning** — MIT  
   https://github.com/Tasihi89/vibe-learning  
   Adopted: brief teach-back calibration and compact flow diagrams when needed. Intentionally excluded: mandatory diagrams every turn and Mac/client-specific UI requirements.

7. **zarazhangrui/codebase-to-course**  
   https://github.com/zarazhangrui/codebase-to-course  
   Intentionally excluded: interactive single-page HTML course generation (passive reading creates an illusion of fluency and bloats the skill).

8. **Agensi VibeLearning listing**  
   https://www.agensi.io/skills/vibelearning-learn-while-you-vibe-code  
   Reference entry only (distribution listing for VuxSussy/VibeLearning, not an independent codebase).

## License Note

The files in this repository are original and released under the MIT License. Upstream projects remain the property of their respective authors under their own licenses.
