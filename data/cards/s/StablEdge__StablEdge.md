# StablEdge/StablEdge

⭐ 41 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/StablEdge/StablEdge) · 组织维护 · 中文 README

**本地桌面 AI Agent：直连自有模型 API 代办编码与文件事务**

基于 Tauri + Rust Host + Python Agent 引擎的桌面应用，用户接入自己的云端或本地模型后，Agent 可修改代码并运行构建测试直至通过、操作浏览器、直接编辑 Word/Excel/PPT，大任务可拆分为并行子 Agent（各占独立 git 分支，审查后合并）。API Key 存于系统凭据库且不进入模型上下文，所有文件/终端/网络操作经 Rust Host 校验。提供 Windows/Linux/macOS 安装包与 TUI 版本，支持 15 种界面语言；另有仅面向企业客户的托管版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行子 Agent 各在独立分支改代码，审查后合并
- 本地知识库索引文档不上传，API Key 存系统凭据库
- 支持 Skill、插件与 MCP 服务器扩展，Agent 可自写插件经批准后加载
- 按天/模型/会话统计 token 与成本

## 适用场景

- 让 Agent 修构建失败并跑通测试后解释改动
- 一句话把文件夹里的发票 PDF 汇总成 Excel
- 通过 IM 通道远程控制家里的电脑

## 场景标签

`编码 Agent` `AI 助手` `浏览器自动化` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L3:  StablEdge Me is an AI assistant that runs on your computer. Connect your own models and let it edit code, run tests
> L25: Connect OpenAI, Anthropic, DeepSeek, Qwen, Kimi and other providers, any OpenAI- or Anthropic-compatible API, or lo
> L155:   UI["UI<br/>React"] <--> Host["Host<br/>Rust · Tauri"]
> L156:   Host <--> Agent["Agent engine<br/>Python"]

## 星数曲线

```mermaid
xychart-beta
    title "StablEdge/StablEdge 星数(近 8 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 28 --> 41
    line [29, 30, 32, 34, 36, 38, 40, 40]
```

2026-12-19 29 → 2027-01-02 40（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e2e093e75b01` · [字段定义](../../DATASET.md)*
