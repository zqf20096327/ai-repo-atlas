# mingjie256/ios-dsh-go-unrestricted

⭐ 4 · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mingjie256/ios-dsh-go-unrestricted) · 个人维护 · 中文 README

**给 AI Agent 用的 skill：教其给 iPhone/iPad 的 DSH Go 配无限制模式**

一个面向 AI Agent 的技能包，SKILL.md 描述为 iPhone/iPad 的 DSH Go 配置「无限制模式」（dsh-purge Community）的主流程。核心机制是绕开 iOS 本机插件管理器的限制（OHOS_PLUGIN_UNSUPPORTED，只接受 npm 纯 JS 包），改在电脑 DSH 主机上安装 ds-harness-remote 与 dsh-purge-community，手机经 DSH Remote 扫码配对后在会话预设中启用无限制模式。文档给出已验证版本表、主机侧五步操作、一条未验证的本地引擎实验路径，以及安全与回退注意事项。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 供 Agent 读取的完整操作流程
- 电脑主机安装插件 + 手机 Remote 扫码配对的路径
- 记录 iOS 本机插件管理器的限制（OHOS_PLUGIN_UNSUPPORTED）
- 附排错、回退与账号信息安全注意事项

## 适用场景

- 让 Agent 按步骤给 iPhone 的 DSH Go 启用无限制模式
- 排查 iOS 本机插件安装失败（OHOS_PLUGIN_UNSUPPORTED）时找替代路径
- 在电脑与手机之间配置 DSH Remote 配对

## 场景标签

 · 领域:AI Agent 技能/教程

## 证据(README 行号)

> L3: **一个给 AI Agent 用的 skill：给 iPhone / iPad 的 DSH Go 配「无限制模式 / 破甲」（dsh-purge Community）。**
> L19: ├── SKILL.md                              # Agent 读取的主流程
> L26: 把整个文件夹放进你所用 agent 的 skills 目录：

## 星数曲线

```mermaid
xychart-beta
    title "mingjie256/ios-dsh-go-unrestricted 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `848fc26000db` · [字段定义](../../DATASET.md)*
