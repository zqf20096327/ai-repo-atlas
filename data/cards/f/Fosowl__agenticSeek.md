# Fosowl/agenticSeek

⭐ 27,763 · Python · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Fosowl/agenticSeek) · [官网](http://agenticseek.tech) · 个人维护 · 中文 README

**本地运行的自主 AI 代理：搜索浏览、写码、拆解任务**

自称 Manus AI 的全本地替代方案：在用户硬件上运行推理模型，代理可自主浏览网页（基于自托管 SearxNG 搜索、读取、填表）、编写并运行 Python/C/Go/Java 代码、自动选择子代理并拆分多步任务，另含语音输入功能（标注进行中）。默认路径完全本地、无需 API key，硬件不足以本地运行时可切换到云 API 提供商。通过 git clone 源码加 Docker Compose 启动 SearxNG 等服务，支持 Web 界面与 CLI 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.5 天,年发版 0,44 位贡献者
- 涨星:近 1 天 **+3**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:WINDOWS / LINUX / WEB · 协议:OPENAI-API / OLLAMA

## 能力要点

- 全自动本地运行：无云依赖，API key 对本地 LLM 用户完全可选
- 自主网页浏览：搜索、读取、提取信息、填写表单（SearxNG 自托管）
- 多代理自动选择与复杂任务拆分执行
- 支持 ollama/lm-studio/openai 兼容 API 等本地与云提供商

## 适用场景

- 让代理代替我搜索资料、筛选简历并汇总结果
- 让 AI 自主写代码、调试并运行程序
- 在无云服务的私有环境中运行自主代理

## 场景标签

`AI 助手` `编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: *A **100% local alternative to Manus AI**, this voice-enabled AI assistant autonomously browses the web, writes code
> L163: |ollama|Yes|Run LLMs locally with ease using ollama as a LLM provider|
> L165: |openai|Yes|Use any OpenAI-compatible API (llama.cpp, Strata, Colibri...); with is_local = True the address must e

## 星数曲线

```mermaid
xychart-beta
    title "Fosowl/agenticSeek 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 27684 --> 27771
    line [27691, 27697, 27704, 27707, 27714, 27719, 27721, 27724, 27728, 27729, 27720, 27721, 27735, 27738, 27743, 27746, 27749, 27752, 27761, 27760, 27757, 27760, 27764, 27763]
```

2026-11-25 27,691 → 2026-12-24 27,763（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `10b1d221c94f` · [字段定义](../../DATASET.md)*
