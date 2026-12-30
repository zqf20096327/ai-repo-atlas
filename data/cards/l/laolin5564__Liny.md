# laolin5564/Liny

⭐ 9 · Swift · MIT · 推送 2026-12-29 · [GitHub](https://github.com/laolin5564/Liny) · [官网](https://liny.laolin.ai/) · 个人维护 · 中文 README

**在电脑和手机上调度多位 AI 编程助手的开源客户端**

开源多模型编程客户端：在桌面打开项目文件夹即可问代码、改文件、跑命令，支持协作分工、并行对话与方案竞赛（同一快照多模型各自实现并用测试命令验收）。手机通过局域网配对连电脑，可看差异、合并或撤回；跨网络可用自建中继（Node.js/Docker）。桌面三平台提供安装包，接入方式包括官方 CLI 账号登录、API 密钥预设、Ollama/LM Studio 本地服务与自定义网关。Mac 功能最全，Windows/Linux 无主持协作等进阶功能；模型调用消耗各服务自身额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种团队流程：并行、汇总、顺序接力、先做后评、方案竞赛
- 方案竞赛按项目测试命令独立验收候选，查看差异后人工决定合并
- 手机扫码配对局域网直连，模型接入留在电脑端
- 接入官方账号、API 密钥、Ollama/LM Studio 或自定义网关（OpenAI/Anthropic/Gemini 协议）

## 适用场景

- 让多个模型分工写代码、审代码、跑测试
- 同一需求让多个模型各出一版，按测试结果选方案
- 离开电脑时用手机查看模型改动并合并或撤回
- 接入已有 Claude Code/Codex/官方账号或本地 Ollama 模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: **Liny 是一个开源的多模型编程客户端。** 在 Mac、Windows 或 Linux 上打开一个文件夹，就能问代码、改文件、跑命令。手机连上电脑，可以接着聊、看差异、合并或撤回。局域网里用一台电脑就能开始，无需 NAS。
> L114: |接入方式|怎么开始|
> L116: |**已有官方账号**|在 Claude Code、使用 ChatGPT 登录的 Codex、Google Antigravity 或 Grok Build 的官方命令行工具里登录。回到 Liny 点「刷新连接」。|

## 星数曲线

```mermaid
xychart-beta
    title "laolin5564/Liny 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 6 --> 10
    line [7, 9]
```

2026-12-27 7 → 2026-12-30 9（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `653435d49f33` · [字段定义](../../DATASET.md)*
