# spule-dev/spule-control

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/spule-dev/spule-control) · 组织维护

**AMD Strix Halo 本地 AI 模型的网页面板：安装、加载与对话**

面向 AMD Strix Halo（Ryzen AI Max，128 GB 内存）单机的本地大模型管理网页：从目录中选择模型并下载（首个模型 53 GB）、加载进内存并在浏览器中对话；每次加载/安装/删除前先展示 dry run，确认后才执行。依赖先安装的 spule 运行程序，以 Rust 编写、systemd 用户服务自启，仅监听 127.0.0.1。可选 OpenRouter 远程模型、Serper/Brave/SearXNG 网页搜索，以及 bubblewrap 沙箱中的 agent 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型目录选择、下载、加载与聊天一体化网页流程
- 所有破坏性/加载操作先显示 dry run，确认后执行
- 支持 OpenAI 兼容 API 地址复制供其他程序调用
- TP=2 双机协同运行同一模型与 gufo/Loom 引擎接入

## 适用场景

- 在 Strix Halo 工作站上一键安装并本地运行大模型
- 通过浏览器界面管理已下载模型与内存占用
- 配置 API key 后让聊天回退到 OpenRouter 远程模型

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L3: spule control is a web page for running AI models on your own computer. You
> L6: The models run in spule, a separate
> L66: `cargo` builds the program; the spule installer has set it up already. If you

## 星数曲线

```mermaid
xychart-beta
    title "spule-dev/spule-control 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c7c2debe9c46` · [字段定义](../../DATASET.md)*
