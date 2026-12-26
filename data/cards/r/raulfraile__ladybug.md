# raulfraile/ladybug

⭐ 436 · PHP · MIT · 推送 2026-12-24 · [GitHub](https://github.com/raulfraile/ladybug) · [官网](https://packagist.org/packages/raulfraile/ladybug) · 个人维护

**PHP 变量调试输出库：生成省 token 的 AI 工具粘贴格式**

替代 var_dump()/print_r() 的 PHP 变量导出库，按运行环境自动选择 HTML、控制台或纯文本输出，支持 JSON/XML 导出，以及面向 AI 工具的 TOON 与紧凑格式导出（后者保留类名与可见性）。通过 Composer 安装，提供 ld()/ldd() 辅助函数与 Dumper 类接口，支持自定义类检查器，无外部依赖无需配置。要求 PHP 8.4+ 及 mbstring 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTML/console/纯文本输出自动选择，JSON/XML 导出
- TOON 与 llm 两种省 token 格式用于粘贴进 AI 工具
- 自定义类检查器扩展
- 无依赖、无配置，composer require --dev 安装

## 适用场景

- 调试 PHP 变量时获得比 var_dump 更可读的输出
- 把变量转储粘贴给 AI 工具时减少 token 占用
- 以 JSON/XML 格式导出变量内容

## 场景标签

 · 领域:开发工具/调试

## 证据(README 行号)

> L3: Simple PHP variable dumper: a readable replacement for `var_dump()` and `print_r()`.
> L7: - Token-efficient exports (TOON and a compact notation) to paste dumps into AI tools

## 星数曲线

```mermaid
xychart-beta
    title "raulfraile/ladybug 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 435 --> 437
    line [436, 436]
```

2026-12-25 436 → 2026-12-26 436（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ed1df0d1ae75` · [字段定义](../../DATASET.md)*
