# FerroxLabs/fuigo

⭐ 21 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/FerroxLabs/fuigo) · [官网](https://www.npmjs.com/package/fuigo) · 组织维护

**开源编码 agent：接任意模型，终端/CI/ACP 三种运行方式**

单一 Rust 引擎实现的编码 agent：读取代码、编辑文件、运行测试，默认在执行命令或改文件前请求许可。同一引擎提供三种运行面：终端交互 UI、headless CLI（供脚本与 CI 调用）、ACP JSON-RPC 服务器（可被 Zed 等客户端驱动）。模型路由支持 API key、ChatGPT/Grok 订阅、OpenAI 兼容网关与本地服务器。内核沙箱默认关闭；工作区内存默认开启。npm 启动器需 Node.js 20+，也可下载预编译二进制或从源码构建；外部 PR 不接受。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一引擎三种运行面：终端 UI、headless `-p` 模式、ACP 服务器
- 权限机制：默认询问、allow/deny 规则、只读计划模式
- 内核级沙箱（Linux Landlock / macOS Seatbelt），默认关闭
- MCP、子代理、技能、插件、钩子与项目规则扩展机制

## 适用场景

- 在终端里让 agent 定位并修复失败测试、补齐端点
- 在 CI 中无人值守跑代码审查与测试修复任务
- 把 agent 以 ACP 协议嵌入编辑器或自己的应用
- 通过 Ollama 等本地服务器运行本地模型驱动编码流程

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: It isn't tied to one model company. Bring an OpenAI or Anthropic key, sign in with your ChatGPT subscription, or ru
> L47: - **One engine, three surfaces.** The same runtime behind the full-screen terminal UI, the headless `-p` command fo

## 星数曲线

```mermaid
xychart-beta
    title "FerroxLabs/fuigo 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-02 21 → 2026-12-31 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6cee9506f153` · [字段定义](../../DATASET.md)*
