# zhubowen-bot/Guncat-Work-for-hmos

⭐ 28 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/zhubowen-bot/Guncat-Work-for-hmos) · [官网](https://appgallery.huawei.com/apptest/955nTWBlvx0) · 个人维护 · 中文 README

**鸿蒙手机上的端侧 AI 工作台：Agent 工具循环与文档直出**

用 ArkTS/ArkUI 构建的鸿蒙原生应用：随包提供原生 shell 执行核（mksh/toybox/git/ssh/node 等编译为 HarmonyOS .so，不经虚拟机）与进程内运行的 CPython 3.12（numpy/pandas/scipy/matplotlib 离线可用）。Agent 端侧闭环含 49 个内置工具与 47 个技能，提供交互模式（一句话直出可操作原生界面）与工作模式（多轮工具循环+沙箱工作区）两种形态，可端侧生成 PPT/Word/Excel。需用户自行配置模型 API（Base URL/Key/Model）；构建需 DevEco Studio 与 HarmonyOS SDK，HAP 约 420 MiB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 shell 执行核：命令为 HarmonyOS .so，fork 直跑，无虚拟机
- CPython 3.12 编译为 HarmonyOS .so 在进程内运行，科学计算库全离线
- 49 个工具 + 47 个技能的端侧 Agent Loop，含上下文压缩与续接
- 交互模式直出原生可操作界面，工作模式对标 DeepSeek Harness

## 适用场景

- 在鸿蒙手机上让 Agent 自主完成长程任务并生成 PPT/Word/Excel
- 离线用 Python 做数据分析与图表绘制
- 一句话生成可拖拽、可改参数的原生界面
- 按九档能力调度切换论文、合同、公文等任务提示词

## 场景标签

`数据分析` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7: **鸿蒙手机上的原生 AI 工作台** —— 用 ArkTS / ArkUI 从零构建，非套壳。**鸿蒙手机可用，不止鸿蒙电脑**：**原生 `shell`**（mksh + toybox/libarchive/git/ssh/no
> L36: - 🧠 **端侧 AgentLoop**：49 个内置工具 + 47 个技能，多轮工具循环、子代理并行派发、定时提醒 / 自主目标 / 会话事件检索、自动载入项目约定、持久化上下文压缩与续接——长程任务在手机上自己跑完，产物落在沙
> L45: |🛠 **工作模式**|**DeepSeek Harness**（dsh，Codex 式 Agent Loop）|多轮工具循环 + 每会话独立沙箱工作区 + 49 个内置工具，长程任务自主执行，端侧直出 PPT / Word / 

## 星数曲线

```mermaid
xychart-beta
    title "zhubowen-bot/Guncat-Work-for-hmos 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-17", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 19 --> 29
    line [20, 22, 23, 24, 25, 26, 28, 28]
```

2026-12-03 20 → 2027-01-02 28（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `c17b790ca8f2` · [字段定义](../../DATASET.md)*
