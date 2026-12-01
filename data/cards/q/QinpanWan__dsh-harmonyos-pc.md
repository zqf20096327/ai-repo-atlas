# QinpanWan/dsh-harmonyos-pc

⭐ 45 · TypeScript · MIT · 推送 2026-11-18 · [GitHub](https://github.com/QinpanWan/dsh-harmonyos-pc) · 个人维护 · 中文 README

**让 DeepSeek Harness 在鸿蒙桌面/平板设备运行的适配方案**

面向 HarmonyOS/鸿蒙设备的 DeepSeek Harness（dsh）适配仓库：提供八套对话模式 Agent 预设（含缓存命中率优化数据）、修复鸿蒙文件系统限制的启动补丁与 node_modules 补丁脚本、GitHub 插件安装器与自更新器等工具链，以及防注入插件和 Copilot 接入插件。安装方式为 npm 安装 dsh 后拷贝预设目录并配置 settings.yaml；部分预设需手动放置自定义插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八套对话模式 Agent 预设，缓存命中率 93.8%–98.0%
- 启动补丁与 node_modules 补丁脚本，绕开鸿蒙文件系统限制
- 全局防注入插件 dsh-prompt-antivirus（block/quarantine/monitor 三模式）
- 纯 JS/文本实现，含插件一键安装器与 dsh 自更新器

## 适用场景

- 在鸿蒙桌面/平板设备上运行 dsh 对话 Agent
- 通过知识库模式对工作区文档做检索问答与笔记整理
- 用 deveco 模式驱动 hvigor/ohpm/hdc 完成鸿蒙应用开发闭环

## 场景标签

`AI 助手` `编码 Agent` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L13: 让 DeepSeek Harness（dsh）在 **HarmonyOS / 鸿蒙** 设备上完整跑起来的全套适配方案。
> L30: > - **启动补丁** `harmony.patch.yml`（web）+ `harmony-headless.patch.yml`（headless）：禁用依赖原生二进制的插件行，让 dsh 不再启动即崩
> L34: > - **工具链**：GitHub 插件一键安装器、dsh 自更新器 + 设置页

## 星数曲线

```mermaid
xychart-beta
    title "QinpanWan/dsh-harmonyos-pc 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-01"]
    y-axis "stars" 31 --> 46
    line [33, 35, 36, 32, 39, 40, 41, 43, 44, 45, 45]
```

2026-10-29 33 → 2026-12-01 45（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `dea9a21059bf` · [字段定义](../../DATASET.md)*
