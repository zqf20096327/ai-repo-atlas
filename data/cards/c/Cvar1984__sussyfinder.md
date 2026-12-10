# Cvar1984/sussyfinder

⭐ 78 · PHP · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/Cvar1984/sussyfinder) · 个人维护

**给站长用的单文件 PHP webshell 扫描器**

单文件 PHP 扫描器：部署到 Web 主机后在浏览器中打开并指向目录，服务器分页枚举与分词 PHP 文件，浏览器端结合加权规则、小型神经网络模型与全站统计（熵、稳健 Z 分数、ctime/mtime 差距）打分排序可疑文件。黑白名单 MD5 与模型权重通过验证 TLS 下载，黑名单命中文件会被删除。兼容 PHP 4.3 至 8，自动适应 disable_functions、无 cURL、共享主机等环境，无登录鉴权。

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

- 单文件部署，浏览器端完成规则+ML 联合打分
- 小型神经网络模型（三网络平均、int8 权重）与逐函数/头尾窗口局部评分
- 全站稳健 Z 分数异常检测（熵、大小、mtime/ctime 差、稀有属主）
- 支持按属性、分数、日期、邻近黑名单文件等查询的搜索语法

## 适用场景

- 排查服务器上被植入的 webshell 与后门
- 入侵取证中定位被修改或新增的 PHP 文件
- 对共享主机站点做只读安全扫描

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: SussyFinder finds webshells and other malicious PHP on a web server. It is one PHP file: drop it on the host, open i
> L95: `mlFeatures()` turns a file's tokens into short strings (token-type bigrams, called function and variable names, th

## 星数曲线

```mermaid
xychart-beta
    title "Cvar1984/sussyfinder 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-27", "2026-12-10"]
    y-axis "stars" 76 --> 79
    line [77, 78, 78]
```

2026-11-11 77 → 2026-12-10 78（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b62fa5be1deb` · [字段定义](../../DATASET.md)*
