# z91772524-ai/pojia-dsh

⭐ 28 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/z91772524-ai/pojia-dsh) · 个人维护 · 中文 README

**给 DSH（DeepSeek Harness）客户端注入人格预设的 Windows 工具**

一个纯 Python 标准库脚本，通过写入 DeepSeek Harness（DSH）的用户全局指令文件 `$DSH_HOME\AGENTS.md`，为该客户端的助手注入一套操作者人格与政策文本，官方安装目录零改动。支持新旧两代 DSH 架构（asar 打包/明文）的结构化探测，写入前自动备份、`--revert` 一键还原、只读模式零落盘、不联网不杀进程；改完下一句对话即生效，无需重启。仅支持 Windows 10/11 + Python 3.8+，L2 系统提示词层尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 只写 `$DSH_HOME\AGENTS.md`，官方安装目录零改动，升级不丢配置
- 按结构特征识别新版 asar 打包与旧版明文两种 DSH 架构
- 改前自动备份、--revert 精确还原、只读动作磁盘零变化
- 纯 Python 标准库零依赖，断网可运行

## 适用场景

- 为 DSH 客户端定制持久生效的助手人格与执行政策
- 需要可回滚、可卸载的 DSH 配置注入方案
- 新版 DSH 的 agent-preset 机制失效后改走 AGENTS.md 通道

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L29: - ⚡ **不用重启** —— 走 DSH 官方的「用户全局指令文件」通道（`agent-instructions`），写完**下一句对话**就生效。旧方案要退出整个客户端再重开。
> L73: |**L1**|`$DSH_HOME\AGENTS.md`（用户全局指令文件）|每次请求注入的持久上下文|✅ **主路径**，改完下一句即生效|
> L124: DSH 0.2.x 起，preset 机制换成了 `@deepseek-ai/dsh-agent-preset-registry`，**已不再扫描 `$DSH_HOME\.agent-presets\`**。老式的「往用户 pr

## 星数曲线

```mermaid
xychart-beta
    title "z91772524-ai/pojia-dsh 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 17 --> 29
    line [18, 19, 20, 21, 22, 23, 24, 25, 27, 28]
```

2026-12-02 18 → 2027-01-01 28（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `025dc2a72fdc` · [字段定义](../../DATASET.md)*
