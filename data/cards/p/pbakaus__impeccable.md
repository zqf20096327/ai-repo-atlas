# pbakaus/impeccable

⭐ 126,215 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/pbakaus/impeccable) · [官网](https://impeccable.style) · 个人维护 · 中文 README

**为编码 agent 提供设计词汇与审校命令，消除 AI 设计模板化产出**

Impeccable 以技能形式安装到多种编码 agent（Claude Code、Codex CLI、GitHub Copilot 等），提供 24 个设计相关命令：steer 类调整界面风格，critique/audit 做可用性与质量审查，外加 63 条确定性规则的 slop 检测器（无 LLM、无 API key）。通过 init/document 生成 PRODUCT.md 与 DESIGN.md 维持项目上下文。检测器可在 agent 内、CI/终端（CLI，支持 GitHub code scanning/SARIF 上传）和 Chrome 扩展三种方式运行。安装需 npx，也可 git submodule 或手动复制；不支持 hook 的工具只能手动安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个设计命令：steer/review/finish/live/plan 五类
- 63 条确定性 slop 检测规则，无 LLM、无 API key
- Live 模式在浏览器中选择元素并热替换变体，写回源码
- CLI 支持 SARIF/GitHub code scanning 集成到 PR

## 适用场景

- 让编码 agent 生成的界面摆脱 Inter 字体、紫蓝渐变等默认套路
- 对已有页面或组件做可用性评分与 P0-P3 排序的技术审查
- 在 CI 中扫描 UI 文件并将设计问题以告警形式留在 PR 上
- 在浏览器中实时迭代某个元素的设计变体

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: The bar for what you ship when you build with AI agents. Inside your agent, Impeccable removes slop, improves what's
> L15: Works with Claude Code, Grok Build, Codex CLI, GitHub Copilot, Devin, Replit Agent, Gemini CLI, OpenCode, Google An
> L31: - **A slop detector.** 63 deterministic rules flag the tells above, plus quality problems like cramped padding and 

## 星数曲线

```mermaid
xychart-beta
    title "pbakaus/impeccable 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 109866 --> 127701
    line [111352, 112119, 112846, 113404, 113982, 114466, 114949, 115636, 116854, 117495, 118014, 118455, 118933, 119706, 120636, 121376, 122024, 122481, 122973, 123627, 124648, 125119, 125535, 125849, 126215]
```

2026-11-16 111,352 → 2026-12-15 126,215（+14,863）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `d6b122ad2d02` · [字段定义](../../DATASET.md)*
