# geisusu/muse-phone-control

⭐ 19 · Kotlin · MIT · 推送 2026-12-05 · [GitHub](https://github.com/geisusu/muse-phone-control) · 个人维护 · 中文 README

**让 Muse agent 经隧道操控用户自有手机/电脑的 Skill+安装器**

muse-phone-control 提供一个 Skill（仓库根目录即 SKILL.md）与一键安装器（体检→配置→部署→自检），使 Muse 通过反向 SSH 隧道、adb、Intent 深链和手机本地 agent 操作用户自有设备；代码级操作优先，截图识别只作兜底验证。主线为已 root 安卓手机（KernelSU 开机自启、隧道跑在 DSH Go 的 proot Ubuntu 中），无 root 平板为能力受限的第二终端，Windows 支持为模板、未经真机验证。默认 Ask 模式下付款、验证码、方案选择三处需人工确认；用户显式授权后可切换 Autonomous 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 操控优先级：Intent 深链 > adb 命令 > agent /input > 截图确认
- 从 APK 静态提取 Manifest 入口与 dex 路由生成深链，逐条验证入库
- 手机/平板/电脑三端互通，支持定时任务与异步代办
- 默认 Ask 模式在付款、验证码、方案选择三处停下询问（human-in-the-loop）

## 适用场景

- 让 agent 替我在手机 App 里订外卖、订机票、买东西
- 给平板下定时指令，到点自动执行守时型任务
- 远程操控自己的手机，办完事后向我汇报

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: muse-phone-control 是一个让 Muse 操控用户自有设备的 Skill + 安装器，解决的是
> L10: 验证）。仓库根目录即 SKILL.md，配一键安装器（体检→配置→部署→自检）。装好后你一句话
> L86: 第 6 步 交给 Agent：把本仓库装成 Skill（根目录即 `SKILL.md`），之后对 Agent 说「检查手机连接」「打开某 App」「截图看看」即可，它会按 SKILL.md 的流程调用 `scripts/` 下的脚

## 星数曲线

```mermaid
xychart-beta
    title "geisusu/muse-phone-control 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 20
    line [3, 5, 6, 8, 11, 15, 16, 17, 18, 19, 19]
```

2026-12-05 3 → 2027-01-02 19（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a75bfc547cdc` · [字段定义](../../DATASET.md)*
