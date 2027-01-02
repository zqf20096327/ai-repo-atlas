# Olmustur/claude-ile-solidworks

⭐ 7 · CC-BY-4.0 · 推送 2026-12-09 · [GitHub](https://github.com/Olmustur/claude-ile-solidworks) · 个人维护

**教 AI 代理画 CAD 的实验日志：57 次尝试与 123 个模型文件**

一份土耳其语的实验日记，记录作者四周内让 Claude 通过 MCP 连接与 PowerShell/C# 脚本直接调用 SolidWorks COM API 建模的过程：57 次尝试覆盖首件零件、逆向建模、钣金、多代理分工与 19 个机构动学试验。每次结果都以公式与重新建模方式实测验证。仓库同时提供 123 个 SolidWorks 文件、110 个 STEP 与 108 个 STL 模型，无 SolidWorks 也可在浏览器查看 STL，需要 SolidWorks 2024 SP1 打开原生文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 57 次实验日记，含失败记录与六条总结性教训
- 123 个 SolidWorks 文件、110 个 STEP、108 个 STL 模型文件
- 通过 MCP 与 COM API 脚本驱动 SolidWorks，无鼠标键盘操作
- 3 组盲测集给出可量化的学习曲线（2/10→9/10）

## 适用场景

- 了解 AI 代理通过 SolidWorks API 建模的可行做法
- 复用仓库中的 STEP/STL 机构模型
- 参考多代理分工与自检的实验流程

## 场景标签

 · 领域:CAD/机械工程

## 证据(README 行号)

> L13: Bu depo o dört haftanın günlüğü: 57 deneme, ne yapıldığı, neyin kırıldığı ve ne öğrenildiği.
> L30: - **Araç:** SolidWorks 2024. Claude, SolidWorks'e bir MCP bağlantısı ve PowerShell/C# betikleriyle doğrudan COM API

## 星数曲线

```mermaid
xychart-beta
    title "Olmustur/claude-ile-solidworks 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-22", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 8
    line [4, 5, 6, 7, 7]
```

2026-12-16 4 → 2027-01-02 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ad08f8c07aa4` · [字段定义](../../DATASET.md)*
