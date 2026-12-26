# kargnas/skills

⭐ 10 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/kargnas/skills) · [官网](https://kargn.as) · 个人维护

**供 Claude Code/Codex/OpenCode 使用的个人 Agent 技能集合**

作者 Sangrak 公开的个人 Agent 技能仓库，摘录其在 Claude Code、Codex、OpenCode 中使用的技能，每个技能以标准 skills/<名称>/SKILL.md 结构独立存放。共 16 个技能，覆盖项目结构整理（ai-ready）、VS Code/Cursor 配置生成、技能管理与提示词润色、去 GPT 文风改写、Git trailer 决策记录、UI 多方案预览、多平台设计规范、长任务 HTML 报告、Slack 只读抓取、GitHub/技能检索等。通过 npx skills 命令安装，亦可作为 Claude Code / Codex 插件市场安装。许可证为 PolyForm Noncommercial 1.0.0，商用需作者另行许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个独立 SKILL.md 技能，支持 npx skills 批量或单个安装
- 可作为 Claude Code 插件市场与 Codex CLI 0.146.0+ 插件安装
- 含 UI 多方案浏览器预览（ui-buffet）与并行子代理投票选最小补丁机制
- 附 macOS/Android/iOS 等多平台设计规范与对比度检查脚本

## 适用场景

- 为 Claude Code 等编码代理补充项目整理、配置生成类技能
- 在实现 UI 前生成并比较多套设计方案
- 让代理对长任务产出可分享的 HTML 报告
- 查找并按持续维护度排序开源库与可用技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: 제가 Claude Code, Codex,
> L4: OpenCode에서 사용하고 있는 스킬들 중 일부를 발췌하여 올렸습니다.
> L6: 각 스킬은 표준 에이전트 스킬 구조인 `skills/<이름>/SKILL.md` 형태로 독립되어 있습니다.

## 星数曲线

```mermaid
xychart-beta
    title "kargnas/skills 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `93d2f4aed924` · [字段定义](../../DATASET.md)*
