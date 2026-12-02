# Laurent928/dsh-thinking-guard

⭐ 4 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Laurent928/dsh-thinking-guard) · 个人维护 · 中文 README

**DSH 插件：检测并清理思考通道里的占位循环**

面向 DeepSeek Harness（DSH）的插件，处理推理模型在思考通道中反复输出「做。/好。」类占位行的现象。默认档位在发请求前逐行剥离历史里的占位行、保留正文，切断模型模仿自身的循环；可选更高档位在死循环时掐断生成并伪造只读调用推进流程。附带 npm run analyze 会话体检脚本与测试，提供带门控、冷却等可调配置。只从 GitHub zip 安装，作者声明 npm 上同名包非本项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发请求前逐行剥离占位行，默认档不打断生成
- 流内判据（精确周期、短行连续、英文句重复）决定掐断时机
- npm run analyze 只读扫描既有会话日志做体检
- 安装脚本自动备份并支持失败反序回退

## 适用场景

- DSH 会话里模型思考通道长时间空转时自动清理历史
- 上线前用体检脚本扫描已有会话判断是否存在空转
- 需要保留思考正文、只去掉填充行的场景

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L19:  思考通道空转守卫 — 模型反复写「做。/好。/嗯。」的时候，
> L124: 分两层。**第一层是主路，只要开着「整理」就始终生效**：
> L341: npm run analyze                    # 扫 $DSH_HOME/sessions

## 星数曲线

```mermaid
xychart-beta
    title "Laurent928/dsh-thinking-guard 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `0a7ded2251e1` · [字段定义](../../DATASET.md)*
