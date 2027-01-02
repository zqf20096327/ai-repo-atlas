# Fostanico/hoi4-ai-modding-skills

⭐ 15 · Python · CC-BY-SA-4.0 · 推送 2026-12-17 · [GitHub](https://github.com/Fostanico/hoi4-ai-modding-skills) · [官网](https://www.npmjs.com/package/hoi4-ai-modding-skills) · 个人维护 · 中文 README

**面向 HOI4 模组开发者的 AI Agent 技能与本地 MCP 服务器套件**

针对 Hearts of Iron IV 1.20 模组开发的三个 Agent Skills 套件：hoi4-review-debug（现有模组审计、Mod Doctor 跨文件诊断、日志与崩溃分诊）、hoi4-pdx-modding（PDX 语法与跨文件契约、本地化、静态校验）、hoi4-content-builder（从自然语言描述生成事件、决议、国策等完整内容）。另附两个零依赖本地 MCP 服务器：只读证据服务器 hoi4_local（含 458 条控制台命令查询，离线运行、无需 API key）与默认关闭的实时测试控制服务器 hoi4_desktop。通过 npm/Codex 插件或手动复制安装，适配 Codex、Cursor、Claude Code、Gemini CLI 等客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | CC-BY-SA-4.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个技能覆盖模组审计、语法校验与内容生成的完整工作流
- hoi4_local MCP 服务器离线搜索 458 条 HOI4 1.20 控制台命令且无需 API key
- Mod Doctor 2 输出 Text/JSON/Markdown/SARIF 格式并区分确认缺陷与启发式线索
- hoi4_desktop 提供进程白名单限定的 Windows 截图与输入控制

## 适用场景

- 让 AI 客户端对现有 HOI4 模组做跨文件审计与崩溃日志分诊
- 从自然语言描述生成带多语言本地化的模组内容
- 在离线环境下查询 HOI4 1.20 控制台命令

## 场景标签

`编码 Agent` `代码生成` `工作流自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: A composable suite of three Agent Skills for *Hearts of Iron IV* modding across **Codex, Google Antigravity, Cursor
> L25: - **Read-only evidence server (`hoi4_local`, 6 tools)**, bundled with the Codex Plugin and npm package: discovers y

## 星数曲线

```mermaid
xychart-beta
    title "Fostanico/hoi4-ai-modding-skills 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 16
    line [13, 15, 15]
```

2026-12-04 13 → 2027-01-02 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `abc3da01532b` · [字段定义](../../DATASET.md)*
