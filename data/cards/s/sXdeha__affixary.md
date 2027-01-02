# sXdeha/affixary

⭐ 4 · C# · 推送 2027-01-01 · [GitHub](https://github.com/sXdeha/affixary) · [官网](https://github.com/sXdeha/affixary/releases/latest) · 个人维护

**Path of Exile 2 玩家的物品判定悬浮窗：粘贴即知穿/分解/卖**

Windows 悬浮窗工具：在游戏内对物品按 Ctrl+C，应用读取剪贴板中的英文物品文本，与已录装备和导入的 build（Maxroll/Mobalytics 指南或 PoB2 代码）对比，给出 Equip/Salvage/Disenchant/Sell/Upgradable 判定及属性得失。判定由用户自选的 AI 模型完成（Gemini 免费额度、ChatGPT、Claude 或无 key 手动粘贴）。依赖 .NET 10 Desktop Runtime，安装器未签名会触发 SmartScreen 提示；另附 vendor 比价模式、 weakest slot 提示与内置更新机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ctrl+C 复制物品即输出 Equip/Salvage/Sell 等判定与属性得失对比
- 支持导入 Maxroll/Mobalytics 指南或 PoB2 代码作为判定依据
- 多模型可选：Gemini 免费额度、ChatGPT、Claude 或无 key 手动粘贴问答
- Vendor 模式比对商店多个出售品并推荐购买项

## 适用场景

- 打宝时快速决定一件稀有装备是穿、分解还是卖
- 商店购物时比较多个出售品哪个值得买
- 按导入的 build 计划检查装备替换是否会破坏抗性上限

## 场景标签

 · 领域:游戏/桌面工具

## 证据(README 行号)

> L16: Press **Ctrl+C** on the item. Affixary compares it with what you are wearing, looks at your build, and puts the ans
> L18: The app does the stat math, an AI model makes the call. You use your own key for that, and Gemini has a free quota.
> L110: - The verdict is advice from a language model, checked against the stats Affixary can read. It can be wrong, espec

## 星数曲线

```mermaid
xychart-beta
    title "sXdeha/affixary 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `64a182c37154` · [字段定义](../../DATASET.md)*
