# carsaimz/xcoder

⭐ 12 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/carsaimz/xcoder) · [官网](https://xcoderapp.vercel.app) · 个人维护

**面向 Android 的离线优先移动代码编辑器，内置 AI agent 与终端**

Acode 的 fork，基于 Cordova 与 CodeMirror 6 构建。提供 100+ 语言语法高亮、LSP（诊断/补全/重命名）、isomorphic-git 版本控制、proot 运行的 Alpine Linux 终端、本地 HTTP 预览服务器与 16+ 社区插件市场。AI 部分带 agent/子 agent：读写文件、沙箱执行 JS、联网搜索、GitHub 工具、驱动真实终端，三级自治且敏感操作需确认；内置无密钥 provider（Pollinations）及约 20 个预设 provider，也支持任意 OpenAI 兼容端点。30 种界面语言，账号可选，登录仅经官网 deep link。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI agent 可驱动真实 Alpine Linux 终端并自主决策下一步（三级自治）
- AI provider 管理器：内置无密钥 Pollinations，预设约 20 家厂商与任意 OpenAI 兼容端点
- CodeMirror 6 编辑核心 + LSP + isomorphic-git + proot 终端
- 30 种界面语言，无广告无遥测，登录仅经官网 deep link

## 适用场景

- 在 Android 手机/平板上写代码并跑真实 Linux 终端命令
- 通过 AI agent 让模型代为修改项目文件、运行测试并修复失败
- 自带 API key 或用内置免费 provider 在移动端对话式编程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L36: O XCoder é um editor de código mobile-first para Android focado em privacidade
> L46: - 🤖 **Assistente de IA com agentes e subagentes** — traga sua própria chave
> L273:  - Or point to **any OpenAI-compatible endpoint** (Ollama, LM Studio, vLLM, LiteLLM).

## 星数曲线

```mermaid
xychart-beta
    title "carsaimz/xcoder 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-27", "2026-12-31"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-10 10 → 2026-12-31 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `19f68dcae441` · [字段定义](../../DATASET.md)*
