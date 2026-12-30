# kargnas/laravel-ai-translator

⭐ 250 · PHP · MIT · 推送 2026-12-28 · [GitHub](https://github.com/kargnas/laravel-ai-translator) · [官网](https://kargn.as/projects/laravel-ai-translator) · 个人维护

**用 AI 自动翻译 Laravel 语言文件的开发者工具**

以 Laravel 包形式提供的语言文件翻译工具：扫描 lang 目录下的语言文件夹，将源语言（默认英文）的 PHP 语言文件通过 AI 模型翻译为其他语言，生成翻译文件。保留变量、HTML 标签、复数代码与嵌套结构，支持自定义翻译规则与语言风格，通过分块请求降低 API 成本，并对每条翻译做缺失文本、丢失变量、丢失 HTML 标签的校验，校验失败不保存。附带未使用翻译键检测清理、翻译清理（clean）与多语言并行翻译命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ai-translator:translate / translate-parallel 命令批量翻译 lang 目录语言文件
- 校验每条 AI 翻译的变量与 HTML 标签完整性，失败不保存
- 分块处理多个字符串以减少 API 调用与成本
- find-unused 命令扫描代码库检测并清理未使用翻译键

## 适用场景

- 为 Laravel 项目批量生成多语言翻译文件
- 更新提示词或模型后清理并重新生成翻译
- 清理代码库中不再使用的翻译键

## 场景标签

 · 领域:开发工具/国际化

## 证据(README 行号)

> L58: Laravel AI Translator is a powerful tool designed to streamline the localization process in Laravel projects. It au
> L71: - Automatically detects all language folders in your `lang` directory
> L168: php artisan ai-translator:translate

## 星数曲线

```mermaid
xychart-beta
    title "kargnas/laravel-ai-translator 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 249 --> 251
    line [250, 250]
```

2026-12-01 250 → 2026-12-30 250（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `397e9a7c883e` · [字段定义](../../DATASET.md)*
