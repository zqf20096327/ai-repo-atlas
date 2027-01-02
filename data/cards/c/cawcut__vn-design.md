# cawcut/vn-design

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/cawcut/vn-design) · [官网](https://www.vlognow.me) · 个人维护

**让 AI agent 在 VN 剪辑软件中生成可编辑视频项目的开源技能**

VN-Design 是一个开放源码的 agent 技能（Apache-2.0），通过 VN（VlogNow 剪辑软件）自带的 MCP 服务器，让 AI agent 以 VN 自身的素材（色块、文本、形状、字幕、关键帧、转场、配音）逐步搭建时间线项目，仅在 VN 无法实现时才生成动画 SVG。输出不仅是成片 mp4，还包括可继续在桌面端或手机端编辑的 VN 项目，agent 能读取用户的手动修改并继续工作。仓库附带 `vn-design`/`vnd` 命令行工具，用于校验风格包、规划制作、生成 MCP 调用序列与测量参考视频；VN 本体是闭源产品，不包含在本仓库内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 VN 官方 MCP 服务器在时间线上逐项搭建项目，所有元素保持可编辑
- 提供参考视频分析（analyze video）与成片对比（compare video）本地工具
- 内置 19 个示例风格包，支持复用与分享统一视觉风格
- 三种创作路径：从想法、从参考视频 1:1 复刻、从风格包生成

## 适用场景

- 用一段话让 agent 生成竖屏短视频并输出到 TikTok/Instagram/YouTube
- 把已有参考视频复刻成 VN 里可逐项修改的工程
- 把长视频切成带字幕的竖屏片段
- 把脚本和录音转成讲解视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L27: VN-Design is an open-source skill that lets an AI agent make video in **VN**, the photo and video editor by VlogNow
> L28: agent decides a look and builds the project step by step through VN MCP from VN's own
> L34: That way of working is open and extensible. VN-Design is Apache-2.0 and gives you an agent skill, rules for what to

## 星数曲线

```mermaid
xychart-beta
    title "cawcut/vn-design 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 10
    line [3, 4, 5, 6, 8, 9, 9]
```

2026-12-18 3 → 2027-01-02 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b50a5836163b` · [字段定义](../../DATASET.md)*
