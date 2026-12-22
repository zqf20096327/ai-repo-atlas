# Cvar1984/sussyfinder

⭐ 78 · PHP · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Cvar1984/sussyfinder) · 个人维护

**单文件 PHP 网页版 webshell 扫描器：检测服务器上的恶意 PHP 后门**

部署方式为单个 main.php 文件：放到主机上用浏览器打开并指向目录即可扫描。服务端逐页列出并分词所有 PHP 类文件，浏览器端用加权规则、梯度提升决策树模型和全站统计（字节熵、稳健 Z-score、ctime/mtime 差异、稀有属主）打分排序可疑文件。内置 MD5 白/黑名单（黑名单命中即删除文件）与 MHR 哈希比对；无登录机制，README 明确要求设置不可猜测的文件名或用后即删。兼容 PHP 4.3 至 PHP 8，无外部依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 PHP 文件部署，无需外部依赖，兼容 PHP 4.3–8
- 规则加权分数 + 梯度提升树 ML 分数 + 全站熵与稳健 Z-score 异常检测
- MD5 黑名单命中自动删除文件，白名单跳过官方发布文件
- 支持属性查询、正则、数值与日期范围的文件搜索语法

## 适用场景

- 排查网站服务器上被植入的 PHP webshell 后门
- 入侵取证时按时间与目录关联分析可疑文件
- 只读模式下对主机 PHP 文件做安全性巡检

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: SussyFinder finds webshells and other malicious PHP on a web server. It is one PHP file: drop it on the host, open i
> L95: `mlFeatures()` turns a file's tokens into short strings (token-type bigrams, called function and variable names, fu

## 星数曲线

```mermaid
xychart-beta
    title "Cvar1984/sussyfinder 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-22"]
    y-axis "stars" 76 --> 79
    line [77, 78, 78]
```

2026-11-23 77 → 2026-12-22 78（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `7869bc04db95` · [字段定义](../../DATASET.md)*
