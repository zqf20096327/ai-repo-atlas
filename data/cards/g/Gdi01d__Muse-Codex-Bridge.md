# Gdi01d/Muse-Codex-Bridge

⭐ 3 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Gdi01d/Muse-Codex-Bridge) · 个人维护 · 中文 README

**让云端 Muse 直接指挥本地 Codex 的桥接工具，免去人工传话盯梢**

在用户本地电脑上运行的桥接程序，把云端助手 Muse 与本地 Codex 桌面端连接起来：Muse 可向用户已有的 Codex 会话派发任务、中途纠偏、暂停取消，并在完成后接收经核验的结果汇报。桥接通过 Tailscale 私有网络配对，键在本地生成，代码不上传。Windows 完整支持，macOS/Linux 为实验性；首次连接需手动配对，桥随登录自启。项目定位是移除'人在两个 AI 之间传话'的环节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Muse 直接派发/纠偏/暂停/取消 Codex 会话内任务，带操作回执
- 自愈机制：配额等待自动恢复、错误自动重试（默认10次）、重启后桥自恢复
- 项目绑定固定 Codex 会话，避免新建会话与上下文丢失
- 本地控制台（127.0.0.1:18766）查看队列与状态，密钥本地生成

## 适用场景

- 离开电脑时让 Muse 盯着 Codex 把任务做完
- 夜间派发主页改版等开发任务，回来直接看结论
- 多个并行项目在透明队列中排队推进

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L36: So we removed ourselves from the middle — Muse commands Codex directly, and watches until it's done.
> L43: > We do the opposite — **the bridge plugs into your native Codex.**
> L159: (the only one you touch), **8766** is Muse's dispatch interface.

## 星数曲线

```mermaid
xychart-beta
    title "Gdi01d/Muse-Codex-Bridge 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1eb6b27b0831` · [字段定义](../../DATASET.md)*
