# xRahul/GroupingMessages

⭐ 20 · Java · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/xRahul/GroupingMessages) · [官网](https://github.com/xRahul/GroupingMessages/releases/latest) · 个人维护

**Android 短信应用：按用户自定义类别自动分类 SMS**

一个 Android 应用，读取收件箱短信并自动归类到用户自定义的类别。分类器完全在设备上运行，采用 TF-IDF 词余弦与字符三元组相似度的混合方式；每个用户的模型由自己移动消息的训练行为习得，纠正类别会触发再训练并传播到已存储的相似消息。支持未知类别兜底、按类别搜索与已读管理、批量操作、数据库备份与可选口令加密。除可选的更新检查外无任何网络请求。分发渠道为 F-Droid 与 IzzyOnDroid，不面向 Google Play。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端混合分类器：词 TF-IDF 余弦 + 字符三元组相似度，可配置相似度模式与阈值
- 模型随用户训练更新，纠正类别可传播到已存储的相似消息
- 全部 SMS 处理在设备上完成，唯一网络调用为默认关闭的更新检查
- 数据库备份/恢复支持可选口令加密

## 适用场景

- 把银行、购物、验证码等短信按自己的类别整理
- 隐私敏感场景下本地处理短信而无需外部 API
- 用一次性训练让后续相似短信自动归入对应类别

## 场景标签

 · 领域:移动工具/信息整理

## 证据(README 行号)

> L10: An Android app that automatically categorizes your SMS into categories of your choice.
> L25: - Categorizes SMS from your inbox when you open the app, using a hybrid on-device
> L26:  classifier (word TF-IDF cosine + character-trigram similarity, see

## 星数曲线

```mermaid
xychart-beta
    title "xRahul/GroupingMessages 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-25 20 → 2026-12-24 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d8b20e2c3730` · [字段定义](../../DATASET.md)*
