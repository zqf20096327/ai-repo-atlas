# loophalt/hukix

⭐ 26 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/loophalt/hukix) · [官网](https://hukix.dev) · 组织维护

**终端编码 Agent：一条提示生成可部署网站与应用并内置安全扫描**

以 Python 3.10+ 标准库实现的终端编码 Agent，流程为：接收单条提示后规划项目、选择脚手架、写文件、执行构建、自修复错误，并调用内置的 Loophalt 安全扫描器后才结束。支持读取任意 URL 先做站点画像（技术栈、SEO、站点地图、联系人）再生成代码。零第三方依赖，通过 API key 接入托管模型，或经 Ollama/LM Studio/llama.cpp/vLLM 预设运行本地模型；--offline 模式阻断外联、仅接受环回地址端点。支持从 Claude Code、Cursor 等其他编码 Agent 导入既有配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单提示全流程：规划→脚手架→构建→自修复→安全扫描
- 零依赖，仅用 Python 3.10+ 标准库实现
- 四种本地模型预设与 --offline 离线模式（阻断外联与托管供应商）
- hukix import 从 Claude Code/Codex/Cursor 等迁移配置

## 适用场景

- 从一条提示生成 SEO 就绪的落地页或完整网站
- 离线环境下用本地模型做代码生成与安全扫描
- 把已有的 Claude Code/Cursor 配置迁到 Hukix

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: Hukix is a terminal coding agent (Claude Code-style) built around one
> L13: zero-dependency security scanner — and only then calls the job done.

## 星数曲线

```mermaid
xychart-beta
    title "loophalt/hukix 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-26"]
    y-axis "stars" 2 --> 28
    line [4, 8, 18, 19, 21, 26, 25, 26, 26]
```

2026-12-06 4 → 2026-12-26 26（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ceba8d704edc` · [字段定义](../../DATASET.md)*
