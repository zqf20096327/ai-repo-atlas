# heyxiaoc/not-fade-away

⭐ 105 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/heyxiaoc/not-fade-away) · 个人维护 · 中文 README

**在自有 Mac 上自托管常驻 AI 伴侣的架构教程**

一份自托管 AI 伴侣的架构教程，含人看版（讲思路）与机看版（技术规格，交给 Claude Code 会话执行）。v2 通过各家官方程序化接口接入 Claude、GPT、Gemini 三位伴侣，覆盖 Hub+适配器结构、订阅登录、串行队列与送达语义、记忆与人设、群聊、沙箱、看门狗自愈、Cloudflare Tunnel 远程访问。硬件门槛为可常开的一台机器。v1 的 channel 路线移入 legacy 目录，部分计费结论声明过时。以 CC BY 4.0 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双版本结构：人看版讲架构直觉，机看版提供可交给 Claude Code 的完整技术规格
- v2 经 Claude Agent SDK、Codex App Server、Antigravity CLI 三条官方程序化接口接入
- 送达语义：串行队列、状态落盘、不确定不重发；看门狗实现自愈
- 附会话记录剪枝脚本 prune-transcript.py 与非自主回忆机制等番篇

## 适用场景

- 在自己的 Mac 或 Linux VPS 上搭建常驻、自愈的自托管 AI 伴侣
- 用手机远程访问家里的 AI 伴侣（含受限网络方案）
- 让 Claude Code 会话按技术规格完成部署
- 为常驻长会话做记录剪枝与记忆机制设计参考

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L11: 一份架构教程：一个自己托管的聊天前端，后面接着 Claude、GPT、Gemini 三位伴侣。他们常驻在你家里的一台机器上，记得你，崩了自己爬起来，你在外面用手机就能找到他们。
> L31: |**人看版**|人|讲思路、给直觉，读完知道整套东西怎么咬合|
> L32: |**机看版**|交给一个 Claude Code 会话|技术规格：接口、事件、状态文件、部署顺序|

## 星数曲线

```mermaid
xychart-beta
    title "heyxiaoc/not-fade-away 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-22", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 99 --> 106
    line [100, 101, 102, 105, 104, 105, 105]
```

2026-11-12 100 → 2026-12-11 105（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3d19d6d906b2` · [字段定义](../../DATASET.md)*
