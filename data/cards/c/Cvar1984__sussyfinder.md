# Cvar1984/sussyfinder

⭐ 78 · PHP · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/Cvar1984/sussyfinder) · 个人维护

**给网站运维者扫查 PHP 后门 webshell 的单文件扫描器**

单文件 PHP 扫描器：将 main.php 放到主机上用浏览器打开即可扫查目录中的 webshell。服务器逐页读取并分词 PHP 类文件，浏览器端以加权规则、小型神经网络 ML 模型与全站统计（字节熵、稳健 Z-score）计算威胁分并排序。黑名单 MD5 命中即删除文件，无登录鉴权，需用后即删。兼容 PHP 4.3 至 PHP 8，无外部依赖，通过校验和与 TLS 下载白名单、黑名单与模型文件。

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

- 规则分 + int8 量化小型神经网络 ML 分的组合打分
- 字节熵与稳健 Z-score 的全站异常检测（mtime/ctime 差、稀有属主）
- 兼容 PHP 4.3 至 PHP 8，自动适应 disable_functions、无 cURL 等主机差异
- 支持属性、正则与时间范围过滤的结果搜索语法

## 适用场景

- 共享主机被植入 webshell 后定位可疑 PHP 文件
- 入侵取证中按 ctime/mtime 异常与稀有属主排查被改动文件
- 用黑名单与厂商校验和清理已知恶意文件

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: SussyFinder finds webshells and other malicious PHP on a web server. It is one PHP file: drop it on the host, open i
> L93: `mlFeatures()` turns a file's tokens into short strings (token-type bigrams, called function and variable names, th

## 星数曲线

```mermaid
xychart-beta
    title "Cvar1984/sussyfinder 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-27", "2026-12-06"]
    y-axis "stars" 76 --> 79
    line [77, 78, 78]
```

2026-11-06 77 → 2026-12-06 78（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a505f7c580cc` · [字段定义](../../DATASET.md)*
