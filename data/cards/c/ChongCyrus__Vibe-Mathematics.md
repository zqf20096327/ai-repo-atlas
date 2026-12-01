# ChongCyrus/Vibe-Mathematics

⭐ 52 · JavaScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/ChongCyrus/Vibe-Mathematics) · 个人维护 · 中文 README

**数学研究多代理 preset：让 DSH 内多代理协作求解并交叉验证数学题**

运行在 DeepSeek Harness 内的 agent preset 插件包，安装目录为 vibe-math-vmu，含框架席与成员席两个 preset id。以院士、常驻研究员、临时工的研究所组织形式做多代理数学问题求解，结论须 ≥m 名有表决权者一致布尔票才写入 Verified/ 门槛；支持可调开关的 Lean 形式化验证（框架不内置 Lean，工具链缺失时降级）、compare-and-set 任务板、群聊与会议、断点续跑、中途人工干预与自然语言驱动。状态以加固 JSON 落盘且不写入宿主会话日志。面向在 DSH 中求解数学问题并需要形式化核验的研究者。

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

- 多代理交叉验证：≥3 验证器独立审查→辩论→裁决，v5 需全票一致才写 Verified/
- 可调开关的 Lean 形式化验证（formalVerify，默认 off，框架不内置工具链）
- 断点续跑、中途人工干预、自然语言控制为底座能力
- 状态存研究所目录下的加固 JSON，不写入宿主会话日志

## 适用场景

- 让多代理协作求解数学问题并对结论交叉验证
- 对求解结论做 Lean 形式化核验
- 在 DSH 会话中断点续跑长周期数学研究任务

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L9: > 运行在 **DeepSeek Harness** 内的 **vmu 研究所体系**：**1 个安装目录 `vibe-math-vmu` + 2 个 preset id**（框架席 `vibe-math-vmu`；成员席 `vib
> L10: > 用多代理协作自动求解数学问题并对结论做多代理交叉验证；院士 + 常驻研究员 + 临时工，公共规章、群聊与会议、
> L20: 安装本插件包后，DSH 的预设选择器里会出现**框架席** preset `vibe-math-vmu`（显示名 **Vibe Math VMU**）；DSH ≥ 0.1.7 还会看到**成员席** `vibe-math-vmu-

## 星数曲线

```mermaid
xychart-beta
    title "ChongCyrus/Vibe-Mathematics 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-20", "2026-11-22", "2026-11-25", "2026-12-01"]
    y-axis "stars" 42 --> 53
    line [43, 44, 45, 46, 47, 49, 50, 52, 52]
```

2026-10-29 43 → 2026-12-01 52（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d0afa15655b5` · [字段定义](../../DATASET.md)*
