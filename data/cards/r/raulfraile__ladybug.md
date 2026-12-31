# raulfraile/ladybug

⭐ 436 · PHP · MIT · 推送 2026-12-30 · [GitHub](https://github.com/raulfraile/ladybug) · [官网](https://packagist.org/packages/raulfraile/ladybug) · 个人维护

**给 PHP 开发者的可读变量转储工具，含面向 AI 工具的省 token 导出**

替代 var_dump()/print_r() 的 PHP 变量转储库：根据环境自动选择 HTML、控制台或纯文本输出，支持 JSON/XML 导出；提供 TOON 与紧凑记法两种 token 省用格式，便于把转储结果粘贴进 AI 工具。默认隐藏密码、token 等敏感值并截断超长值，支持为自定义类编写 inspector，无依赖、无配置。要求 PHP 8.4+ 与 mbstring 扩展，通过 Composer 安装，为 Symfony/Laravel 提供集成包。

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

- HTML/控制台/纯文本自动选择输出，支持 JSON 与 XML 导出
- TOON 与紧凑记法两种 token 省用格式用于 AI 工具粘贴
- 隐藏密码、token 等敏感值并截断超长值
- Symfony/Laravel 集成包，无依赖无配置

## 适用场景

- 调试 PHP 变量时替代 var_dump() 获得更可读输出
- 把转储结果以 TOON 格式粘贴给 AI 工具分析
- 转储含敏感信息的数据时避免泄露密码与 token

## 场景标签

 · 领域:开发工具/调试

## 证据(README 行号)

> L8: Simple PHP variable dumper: a readable replacement for `var_dump()` and `print_r()`.
> L12: - Token-efficient exports (TOON and a compact notation) to paste dumps into AI tools
> L53: ## Dumping for AI tools

## 星数曲线

```mermaid
xychart-beta
    title "raulfraile/ladybug 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-31"]
    y-axis "stars" 435 --> 437
    line [436, 436]
```

2026-12-25 436 → 2026-12-31 436（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d8871f9426a2` · [字段定义](../../DATASET.md)*
