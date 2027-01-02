# mokun-app/mokun

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/mokun-app/mokun) · [官网](https://mokun.app) · 组织维护

**面向本地模型的桌面 AI agent：聊天、写码与设计产出可用文件**

开源 AI agent，在本地运行，交付结果是文件而非聊天文本。三种模式：Chat 读写 PDF/Word/Excel 并可分析数据；Code 打开代码库在沙盒中执行命令、编辑文件并用诊断、编译与测试验证完成；Design 从模板或导入的设计系统生成幻灯片与页面并导出多种格式。支持自动化的定时/触发任务，可通过内置 llama.cpp 运行本地模型，或连接 LM Studio/Ollama 等本地服务器及 28 类云端 provider。入口含 macOS/Windows/Linux 应用、终端 CLI 与 Chrome 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 llama.cpp 下载并运行本地模型，自动发现 LM Studio/Ollama/vLLM 等本地服务器
- Code 模式要求以诊断、编译与测试结果证明任务完成，消息级检查点可回退
- MCP client/server 双向支持，兼容 SKILL.md 技能与 Claude Code 插件/hooks
- 自动化任务按计划、文件触发或 @名称运行，支持无 AI 的纯脚本模式

## 适用场景

- 在本地模型上处理票据整理、报价对比等文档工作
- 让 agent 修 bug 并跑测试验证后交付改动
- 从设计系统生成幻灯片与落地页并导出
- 在终端或 CI 中以 headless 方式运行 agent 任务

## 场景标签

`编码 Agent` `AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  An open-source AI agent for local models.
> L25: Mokun is a free, open-source AI agent that runs on your own computer. Hand it a job the way you would ask a colleag

## 星数曲线

```mermaid
xychart-beta
    title "mokun-app/mokun 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `94a825b2ebb8` · [字段定义](../../DATASET.md)*
