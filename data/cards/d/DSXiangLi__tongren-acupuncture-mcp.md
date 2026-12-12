# DSXiangLi/tongren-acupuncture-mcp

⭐ 3 · TypeScript · 推送 2026-12-07 · [GitHub](https://github.com/DSXiangLi/tongren-acupuncture-mcp) · 个人维护 · 中文 README

**给针灸学习者的 3D 穴位 MCP App，装进 AI 对话框**

一个 3D 针灸穴位学习应用，以 MCP App 形式接入 Claude Code/Claude Desktop 等客户端：用户提问时 AI 调用工具在 3D 人体上点亮穴位，回答写在标注卡上；也可用仓库自带预览宿主在浏览器运行。内置 420 个穴位标注、6 部古籍原文联动、149 条配穴方案与自测题。数据规矩为知识内容全部来自书籍与开源结构化数据，AI 只做检索、解释与问答，不生成入库。需要 Node 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3D 人体上标注 362 经穴 + 58 奇穴，点击点亮并浮出标注卡
- 古籍抽屉与 3D 联动，穴名即链接，双向跳转
- 149 条配穴方案可整方批量点亮，三种题型自测
- AI 经 MCP 工具（open_acupuncture_app / highlight_points）控制 3D 展示

## 适用场景

- 在 3D 身体上找穴、认穴、顺经络走一遍
- 向 AI 提问并让相关穴位在模型上同步点亮
- 按病症或古籍配穴方查看一组穴位的空间关系
- 合上书用定位/归经/穴类题自测

## 场景标签

 · 领域:中医教育/3D 可视化

## 证据(README 行号)

> L3: # 铜人 · TongRen · 3D 针灸穴位学习 MCP App
> L10: MCP App
> L182: 如果你的客户端还不支持 MCP App，可以在本机起一个预览宿主，用浏览器打开同一份界面。协议和界面完全一致，只是宿主从 AI 客户端换成了浏览器。

## 星数曲线

```mermaid
xychart-beta
    title "DSXiangLi/tongren-acupuncture-mcp 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `97da9c2f2df6` · [字段定义](../../DATASET.md)*
