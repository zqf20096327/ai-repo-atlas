# StablEdge/StablEdge

⭐ 40 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/StablEdge/StablEdge) · 组织维护 · 中文 README

**本地运行的桌面 AI Agent：直连模型 API 完成编码与办公任务**

基于 Tauri 的桌面 AI 助手，用户自带模型（云 API 或本地推理服务），请求从本机直发提供方，无需注册账号。功能覆盖读写代码并运行构建测试、Git 操作、CI 日志修复、浏览器操作、Word/Excel/PPT 编辑、本地知识库与长期记忆，大任务可拆给并行子 Agent 并经 review 合并。采用 Fair Source 许可（FSL-1.1-ALv2，发布两年后转 Apache-2.0），另设仅面向企业客户的官方版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 支持云厂商与本地推理（Ollama/vLLM/LM Studio/llama.cpp 等），API Key 存系统凭据库
- 子 Agent 并行：各在独立 git 分支改代码，review 后合并
- 本地知识库索引文档不上传，操作经 Rust Host 校验并支持撤销
- 15 种 UI 语言，提供 Windows/Linux/macOS 安装包与 TUI 版本

## 适用场景

- 让 Agent 修好构建失败的项目并解释改动
- 把文件夹里的发票 PDF 汇总成按月分表的 Excel
- 通过 IM 通道远程控制家里的电脑执行任务
- 在本地离线环境用自带模型处理文档与代码

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  StablEdge Me is an AI assistant that runs on your computer. Connect your own models and let it edit code, run tests
> L104: - Local: Ollama, LM Studio, vLLM, llama.cpp, Xinference, LocalAI
> L155:   UI["UI<br/>React"] <--> Host["Host<br/>Rust · Tauri"]

## 星数曲线

```mermaid
xychart-beta
    title "StablEdge/StablEdge 星数(近 8 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 28 --> 41
    line [29, 30, 32, 34, 36, 38, 40, 40]
```

2026-12-19 29 → 2027-01-01 40（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `02653de6f522` · [字段定义](../../DATASET.md)*
