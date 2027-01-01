# 3xian/PinkCollab

⭐ 19 · Kotlin · MIT · 推送 2026-11-29 · [GitHub](https://github.com/3xian/PinkCollab) · [官网](https://3xian.github.io/PinkCollab/) · 个人维护

**手机远程操控 PC 上 OMP 编码会话的 Android 客户端**

面向在自己电脑上运行 Oh My Pi (OMP) 的开发者，提供 Android 客户端：无需手动导入即可读取并继续 PC 上的已有会话，在手机上新建/切换会话，模型与 provider 配置保留在电脑端。架构上由手机 APK 与 PC 端 Gateway 组成，默认经 Tailscale Funnel 提供公网 HTTPS 连接（配对凭证保护），也支持自有 HTTPS 反向代理的 external 传输；PC 端需 Node.js 18+。使用时须先关闭 PC 上对应 OMP 实例，Gateway 不提供 OS 沙箱隔离。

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

- 手机读取并继续 PC 上已有 OMP 对话，滑动切换会话
- Gateway 部署于电脑端，模型 provider 配置不离开本机
- 默认经 Tailscale Funnel 公网 HTTPS，配对凭证访问
- 支持 slash 命令浏览、快捷输入复用与 Stop/End 运行时控制

## 适用场景

- 离开电脑时用手机继续 PC 上的编码会话
- 在手机上为项目目录新建 OMP 会话
- 配对多台手机访问同一台电脑

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: PinkCollab is an **Android client for Oh My Pi (OMP)**. Use OMP on your own computer from your phone.
> L14: - Keep OMP and its model-provider configuration on your computer.

## 星数曲线

```mermaid
xychart-beta
    title "3xian/PinkCollab 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 18, 20, 19, 20, 19, 19]
```

2026-12-02 17 → 2027-01-01 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c6a789b26129` · [字段定义](../../DATASET.md)*
