# autoreg-ai/autoreg

⭐ 13 · MDX · 推送 2026-11-07 · [GitHub](https://github.com/autoreg-ai/autoreg) · [官网](https://autoreg.sh) · 组织维护

**AI 测试自动化桌面应用：据规格自动生成并维护端到端测试**

AutoReg 是一款测试自动化桌面应用：读取用自然语言描述的应用规格（autoreg.md，由配套 AI 编码 agent 技能生成），实时打开应用并生成完整的端到端测试场景与测试计划；测试失败时可自动诊断根因并重新生成。支持通过聊天面板以自然语言生成、运行、修复和编辑测试，生成的测试为可手动编辑的 JSON 文件，每次运行产出日志、截图与可选录屏。需 Windows 10+ 或 macOS，被测应用需有可访问 URL 与测试凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 根据 autoreg.md 规格自动生成完整端到端测试套件
- Autoheal 机制自动分析、定位并重新生成失败测试
- 聊天面板自然语言驱动测试的生成/运行/修复/编辑
- 测试为 JSON 文件可直接编辑；运行附日志、截图与录屏

## 适用场景

- 为 Web 应用快速生成端到端测试套件
- 测试失效后让 AI 自动诊断并修复测试
- 通过对话批量生成、运行或调整测试场景

## 场景标签

`浏览器自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L3: AutoReg is a test automation desktop app that reads a plain-language spec of your application, generates a complete 
> L9: |**1. Get a spec**|Generate `autoreg.md` for your app using the AutoReg skill — installs in seconds into any repo, a
> L122: AutoReg works out of the box with its default model. You can switch models at any time from the chat composer with

## 星数曲线

```mermaid
xychart-beta
    title "autoreg-ai/autoreg 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6a9caef1f903` · [字段定义](../../DATASET.md)*
