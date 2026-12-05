# Cvar1984/sussyfinder

⭐ 78 · PHP · GPL-3.0 · 推送 2026-11-01 · [GitHub](https://github.com/Cvar1984/sussyfinder) · 个人维护

**给站长扫描 PHP 目录找 webshell 后门的单文件工具**

以单个 PHP 文件形式部署的 Web 应用，递归扫描目录中的 PHP 及相关文件并逐个分析恶意代码：token 模式匹配、结构检测（变量调用、字符串拼接函数名、反引号执行等）、Shannon 熵、稳健 Z-score 异常检测、MD5 黑白名单，并通过 WordPress 等官方校验和 API 将与官方发布一致的文件标记为 VERIFIED。内置 4 KB 逻辑回归 ML 模型（浏览器端运行）为威胁评分加分。面向共享主机构建，含限流重试与分页扫描。注意：被拉黑的文件会被自动删除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 PHP 文件、无外部依赖，支持 PHP 4.3 至 8
- token/结构/熵/稳健 Z-score/MD5 黑白名单多层检测
- 通过官方 checksum API 校验 57 个 CMS/框架的发布文件
- 支持 property 查询语法、时间邻近搜索与联动图表

## 适用场景

- 排查共享主机站点被植入的 PHP 后门
- 扫描 WordPress 等站点目录定位可疑文件
- 用 ctime-mtime 差值与邻近搜索追查入侵者放置的文件

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: PHP web application that scans a directory for PHP and related files and analyses each one for malicious code.
> L20: * **Tiny ML model**: a 4 KB logistic regression over hashed token features, run in the browser. Its score adds poin

## 星数曲线

```mermaid
xychart-beta
    title "Cvar1984/sussyfinder 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-11-27", "2026-12-05"]
    y-axis "stars" 76 --> 79
    line [77, 78, 78]
```

2026-11-02 77 → 2026-12-05 78（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2bbc3732c899` · [字段定义](../../DATASET.md)*
