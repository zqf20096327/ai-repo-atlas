# 21pounder/anvil

⭐ 123 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/21pounder/anvil) · 个人维护 · 中文 README

**终端 AI 编码 agent：从粗略想法到可运行代码**

在终端运行的 AI 编码 agent：用户描述要构建或修复的内容，agent 探索仓库、读取搜索文件、应用编辑、运行 shell 命令与测试并汇报变更。支持可恢复会话（anvil -c）、上下文压缩、项目记忆与任务列表；可配置子代理、技能、斜杠命令、MCP 服务器、hooks 与插件。模型侧内置多家 provider 并支持 OpenAI 兼容网关，凭据存于系统 keychain。需 Node.js 22+，经 npm 注册表或 Git 源码构建安装， Apache-2.0/双文件许可（v2 包为 MIT）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可恢复会话与上下文压缩（/resume、/compact），项目记忆跨会话延续
- 内置多 provider 与 OpenAI 兼容自定义网关，终端内查看 token 用量与成本
- MCP 服务器、skills、hooks、插件（本地或 Git）扩展机制
- 权限规则与可选 macOS/Linux shell 沙箱

## 适用场景

- 在现有代码库中定位入口、执行修改并跑相关测试
- 从脚本发起一次性任务（如运行测试并解释失败原因）
- 用斜杠命令、@文件引用在终端内完成多轮编码工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Anvil is an AI coding agent that runs in your terminal. Describe what you want to build or fix, and it can explore t
> L23: - **Choose your model.** Use a built-in provider or an OpenAI-compatible gateway. Review account and model selectio

## 星数曲线

```mermaid
xychart-beta
    title "21pounder/anvil 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 120 --> 124
    line [121, 123, 123]
```

2026-12-12 121 → 2026-12-17 123（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7ee7ba09fe9d` · [字段定义](../../DATASET.md)*
