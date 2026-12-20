# AiratTop/ad-generator

⭐ 24 · PHP · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/AiratTop/ad-generator) · [官网](https://random.airat.top) · 个人维护 · 中文 README

**文本随机化与广告文案批量生成工具（WordPress 插件+CLI）**

基于模板语法生成伪唯一文本的工具，以 WordPress 插件和独立 PHP CLI 两种形式提供。模板支持花括号备选、方括排列、分隔符排列、嵌套指令、特殊字符转义与随机数字插入，可从一份基础模板生成数万种变体并保持可读性。插件通过上传 zip 在 WordPress 后台安装，页面中插入 [ad_generator] 短代码使用；CLI 通过 php 命令运行，接受模板文件、输出数量与输出文件参数。要求 PHP 8.3+，许可证为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模板语法支持备选、排列、分隔符排列与无限嵌套
- 同一模板可生成 24,576 种唯一变体（示例）
- CLI 模式无需 WordPress，可批量指定输出数量
- 提供 %rand% 随机数字与特殊字符转义机制

## 适用场景

- 为多个目录/平台批量提交每份不同的描述文案
- 生成装修、租赁等垂类的广告标题与正文变体
- 批量生成日期、数字、字母等枚举文本

## 场景标签

 · 领域:内容营销/文本工具

## 证据(README 行号)

> L43: A tool for industrial-level generation of pseudo-unique content. Often used when submitting a website to multiple d
> L52: 1. If "text 1" can be replaced with "text 2" or "text 3", wrap with: `{text 1|text 2|text 3}`
> L88: You can run the script via CLI, without installing the WordPress plugin — faster and unrestricted.

## 星数曲线

```mermaid
xychart-beta
    title "AiratTop/ad-generator 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-21 24 → 2026-12-20 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `307d7cd8ea4f` · [字段定义](../../DATASET.md)*
