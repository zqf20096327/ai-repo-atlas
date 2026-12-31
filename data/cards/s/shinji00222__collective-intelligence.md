# shinji00222/collective-intelligence

⭐ 3 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/shinji00222/collective-intelligence) · [官网](https://shinji00222.github.io/collective-intelligence/) · 个人维护 · 中文 README

**面向普通用户的 Windows 数字孪生群聊工作台**

开源的 Windows 数字孪生工作台：用户把经历和判断习惯写入角色文件，可单聊追问，或创建群聊让多个角色先独立表态再共同讨论。角色与记忆以 Markdown/SQLite 存于本机，支持记忆卡核对召回原话、本地工作区目录读写、向量检索与网页/PubMed 检索。两种形态：需 Node.js 22.13+ 与 WebView2 的 Windows 独立版（源码构建便携版），以及以 dsh-persona-twin 插件接入 DeepSeek Harness 的形态。MIT 许可，暂无代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多角色群聊支持先独立表态再讨论的机制
- 角色人设与长期记忆存本机，可查看召回记忆原话
- 支持本地工作区目录读写与向量/网页/PubMed 检索
- 可作为 DSH 插件安装（纯插件包或含 Bot 层合并包）

## 适用场景

- 让多个虚拟角色就产品决策先独立表态再讨论
- 把某个人的判断习惯做成数字孪生角色单独追问
- 为本机 Markdown 角色文件管理记忆与工作区

## 场景标签

`Agent 记忆` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L5: **群体智能** 是一款开源的 Windows 数字孪生工作台。把经历和判断习惯写进角色，单独追问一个人，或让几个人先各自回答，再一起讨论。独立版直接连接你选择的模型，无需安装 DeepSeek Harness。
> L13: 小舟想先看五位用户能不能找到导入入口。林川要留时间演练回滚。阿禾提出周五先开放预约，之后分批邀请。打开「先独立表态」，就能在讨论开始前看到每个人的第一反应。
> L31: 4. 创建群聊，勾选先独立表态，用「新功能要不要在周五上线？」试试，看看各个角色先考虑什么。

## 星数曲线

```mermaid
xychart-beta
    title "shinji00222/collective-intelligence 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d8b837985680` · [字段定义](../../DATASET.md)*
