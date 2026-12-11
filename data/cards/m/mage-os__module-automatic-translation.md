# mage-os/module-automatic-translation

⭐ 33 · PHP · MIT · 推送 2026-12-08 · [GitHub](https://github.com/mage-os/module-automatic-translation) · 组织维护

**Magento/Mage-OS 商店的 AI 内容自动翻译模块**

面向 Magento/Mage-OS 商店的翻译扩展：对商品、分类、页面和静态块内容调用 AI 翻译引擎生成多语言文本。默认集成 DeepL、OpenAI 与 Google Gemini，可通过实现 TranslatorInterface 扩展其他引擎。商品翻译支持按 cron 计划自动执行或后台按钮手动触发，并写入 skip translation 与 last translation date 属性防止重复翻译，支持按天数周期自动重译；分类、页面与静态块仅支持手动翻译，页面/静态块保存时会覆盖原文，需配合 Save & Duplicate 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生集成 DeepL、OpenAI、Google Gemini 三种翻译引擎，接口可扩展
- 商品翻译支持 cron 定时批量执行与后台按钮手动触发
- 通过 skip translation / last translation date 属性标记已译商品，支持按天数自动重译
- 翻译属性、源/目标语言、引擎凭据均可在后台配置，支持按 store view 启用

## 适用场景

- 为 Magento 商店的商品目录批量生成多语言文本
- 定期把商品描述等属性的翻译更新到最新内容
- 为分类、CMS 页面和静态块手动生成目标语言版本

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: The **MageOS Automatic Translation** module allows you to automatically translate content in your Magento store, suc
> L61: - **DeepL**, **OpenAI** and **Google Gemini** are the supported engines by default. You can easily extend the modul

## 星数曲线

```mermaid
xychart-beta
    title "mage-os/module-automatic-translation 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-12 33 → 2026-12-11 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `813f01ea506d` · [字段定义](../../DATASET.md)*
