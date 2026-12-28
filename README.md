# agent-skills-engineering

工程类 Agent Skills（SKILL.md 格式）。每个技能只抽取公开仓库里验证过的机制，用自己的话改写；不整段复制原文。

## 技能清单

| 技能 | 用途 |
|---|---|
| [test-first-loop](skills/test-first-loop/SKILL.md) | 先写失败测试，再写最小实现，循环推进 |
| [thin-slice-delivery](skills/thin-slice-delivery/SKILL.md) | 把大改动切成可独立验证的薄片逐片交付 |
| [five-axis-review](skills/five-axis-review/SKILL.md) | 合并前按五个维度审查改动 |

## 安装

```bash
npx skills add 2873928369s-wq/agent-skills-engineering
```

也可以把需要的 `skills/<name>/` 文件夹复制到你的 Agent 技能目录（不同工具目录不同，常见为项目内 `.claude/skills/`、`.github/skills/` 等，以你所用工具的文档为准）。

## 许可证

本仓库以 MIT 发布，见 [LICENSE](LICENSE)。
