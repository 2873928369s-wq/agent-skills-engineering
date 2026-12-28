# chuwen-skills-engineering

工程类 Agent Skills（SKILL.md 格式）。每个技能只抽取公开仓库里验证过的机制，用自己的话改写，并标注来源与许可证；不整段复制原文。

## 技能清单

| 技能 | 用途 | 机制来源 |
|---|---|---|
| [test-first-loop](skills/test-first-loop/SKILL.md) | 先写失败测试，再写最小实现，循环推进 | mattpocock/skills 的 tdd（MIT） |
| [thin-slice-delivery](skills/thin-slice-delivery/SKILL.md) | 把大改动切成可独立验证的薄片逐片交付 | addyosmani/agent-skills 的 incremental-implementation（MIT） |
| [five-axis-review](skills/five-axis-review/SKILL.md) | 合并前按五个维度审查改动 | addyosmani/agent-skills 的 code-review-and-quality（MIT） |

## 安装

把需要的 `skills/<name>/` 文件夹复制到你的 Agent 技能目录即可（不同工具目录不同，常见为项目内 `.claude/skills/`、`.github/skills/` 等，以你所用工具的文档为准）。也可以用支持 Agent Skills 的安装器按仓库地址安装单个技能。

## 许可证与署名

本仓库改写内容以 MIT 发布。机制来源：

- Matt Pocock, mattpocock/skills — MIT License, Copyright (c) 2026 Matt Pocock
- Addy Osmani, addyosmani/agent-skills — MIT License, Copyright (c) 2025 Addy Osmani

各技能文件末尾均有对应署名。
