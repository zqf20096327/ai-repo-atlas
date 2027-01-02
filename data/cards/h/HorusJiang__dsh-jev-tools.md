# HorusJiang/dsh-jev-tools

⭐ 13 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/HorusJiang/dsh-jev-tools) · [官网](https://www.npmjs.com/package/dsh-jev-tools) · 个人维护 · 中文 README

**DeepSeek Harness 插件：剪枝长输出、筛查注入、交付前核验声明**

以 DSH 插件形式接入智能体工具调用流程，提供三类能力：对超过 2,000 tokens 的工具输出按相关性剪枝（支持 legacy/BM25/hybrid 策略，BM25 可本地离线运行）、对抓取网页筛查面向智能体的可疑指令（阈值 0.75 提醒）、以及 jev_gate 在交付前对最多 16 条声明逐条判定并返回 review/escalate/auto 建议。远程判定走 api.typesafe.ai（TypeSafe API key），引用五分钟失效、内存保留上限 32 条。兼容性范围声明为 DSH 0.3.0-rc.5 与 0.4.0-alpha.1，完整桌面会话待验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- jev_gate 交付前核验最多 16 条声明，返回逐条判定、原因码与整体建议
- 工具输出剪枝支持三种策略，BM25 本地排序无需远程请求
- 网页抓取内容筛查面向智能体的注入指令，告警在缓存命中时也会重现
- jev_recall 按 resultId 分页取回原文，密钥特征与自定义子串过滤

## 适用场景

- 让智能体修复代码后核验其声称的测试是否真实通过
- 长文件读取时只保留与任务相关的片段以节省上下文
- 检查抓取网页中是否包含诱导智能体的可疑指令

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: dsh-jev-tools · DeepSeek Harness × Jev
> L12: **让 DeepSeek Harness 在长输出里找到相关片段，在交付前核对每一条声明。** 插件把 Jev 接入工具调用流程，也提供可离线使用的 BM25 排序。

## 星数曲线

```mermaid
xychart-beta
    title "HorusJiang/dsh-jev-tools 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d65ed692d951` · [字段定义](../../DATASET.md)*
