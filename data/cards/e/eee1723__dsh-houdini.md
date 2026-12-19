# eee1723/dsh-houdini

⭐ 128 · Python · 推送 2026-12-18 · [GitHub](https://github.com/eee1723/dsh-houdini) · 个人维护 · 中文 README

**让 AI Agent 用自然语言构建和维护 Houdini 工程的 DSH Desktop 插件**

DeepSeek Harness（DSH）Desktop 的官方标准插件，在 Desktop 中增加 Houdini 模式：Agent 通过本机 Bridge 与 HOM 调用进入 Houdini 主线程串行队列，可观察、创建、修改节点网络、制作 HDA 与参数界面、重建教程、诊断 cook/依赖问题、运行独立 hython 验证，并区分执行回执、几何检查与视觉验证等不同事实。当前版本仅支持 Windows x64、DSH 0.3.0-rc.3（兼容 rc.2）与 Houdini 21.0/22.0。仓库尚未声明许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在 DSH Desktop 中提供 Houdini 模式，覆盖程序化建模、HDA、渲染与模拟检查
- HOM 调用经本机 Bridge 进入 Houdini 主线程串行队列，支持多窗口工程选择
- 独立 hython 进程验证已保存 HIP 副本，不修改 live 现场
- 区分执行、检查、文件写入与视觉判断的验证状态报告

## 适用场景

- 用自然语言搭建参数化可编辑的 Houdini 程序化资产
- 定位并修复既有工程中指定网络的 cook 错误
- 把确认过的网络整理成可复用 HDA 工具
- 根据本地教程材料重建可继续编辑的教学工程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: DSH-Houdini 是官方 **DeepSeek Harness（DSH）Desktop** 的标准插件。它在 Desktop 中增加一个 **Houdini 模式**，让 Agent 在你明确选择的 Houdini 现场里观
> L30: - **操作真实现场。** 正常 Desktop 路径中的 HOM 调用经本机 Bridge 进入 Houdini 主线程串行队列，不在 GUI 线程做网络等待。

## 星数曲线

```mermaid
xychart-beta
    title "eee1723/dsh-houdini 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-13", "2026-12-19"]
    y-axis "stars" 123 --> 129
    line [124, 125, 126, 127, 128, 128]
```

2026-11-20 124 → 2026-12-19 128（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e5069e9e4000` · [字段定义](../../DATASET.md)*
