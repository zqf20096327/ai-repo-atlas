# MuhammadUsmanGM/code-stick

⭐ 66 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/MuhammadUsmanGM/code-stick) · [官网](https://www.npmjs.com/package/code-stick) · 个人维护

**USB 即插即用离线 AI 编码代理工具包**

将终端编码代理 opencode 与本地模型运行时 Ollama 预构建打包到 U 盘，覆盖 Windows/macOS/Linux 六个目标架构，宿主机无需安装，拔出后无残留。通过 npx 安装器向 U 盘写入引擎与模型（默认推荐 Qwen2.5-Coder 7B），插入任意支持的笔记本后经启动脚本在本机回环地址运行。面向无网/受限环境与隐私敏感代码。限制：USB 2.0 读取速度对大模型不可用，macOS 启动器未公证会被 Gatekeeper 拦截。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预构建 opencode + Ollama，六目标架构，宿主机零安装
- 内置 Qwen2.5-Coder 7B/14B/32B 与 Phi-3 Mini 模型目录及配套 U 盘/内存规格表
- 提供 install/start/doctor/add-model 等 11 个子命令管理 U 盘模型库
- 无遥测、无后台 HTTP，代理进程随退出终止

## 适用场景

- 在银行、医院等无外网的受限机器上使用 AI 编码代理
- 处理有保密协议的隐私敏感代码，不留宿主机痕迹
- 在航班、火车等无网络环境下继续编码
- 在借用或公用电脑上运行自带的离线编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > **Plug in a USB. Get an offline AI coding agent on any laptop.**
> L27: Under the hood it's opencode (terminal coding agent) talking to Ollama (local model runner), both pre-built for eve
> L116: v0.4.1 — OpenCode v1.19.6 and Ollama v0.40.25, including Zstandard archives,

## 星数曲线

```mermaid
xychart-beta
    title "MuhammadUsmanGM/code-stick 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-13", "2026-12-24"]
    y-axis "stars" 64 --> 67
    line [65, 66, 66]
```

2026-11-25 65 → 2026-12-24 66（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c03ce57720b4` · [字段定义](../../DATASET.md)*
