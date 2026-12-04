# ocatak/apache-http-logs

⭐ 15 · CC-BY-4.0 · 推送 2026-11-30 · [GitHub](https://github.com/ocatak/apache-http-logs) · 组织维护

**面向安全研究者的 Apache 访问日志攻击扫描检测数据集**

由论文作者公开发布的 Apache HTTP Server 访问日志数据集：2016 年 12 月在私有实验网络中，用 Acunetix、Netsparker、w3af 三种 Web 漏洞扫描器对测试服务器发起扫描并记录日志，共约 1.8 万行，Apache combined log 格式、IP 均为私有地址。配套 2018 年发表的基于规则的检测方法论文，用于区分攻击导向扫描并检测 SQL 注入与 XSS 尝试。以 CC BY 4.0 许可发布，引用需标注来源论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个扫描器（Acunetix/Netsparker/w3af）产生的访问日志文件
- 日志为 Apache combined log 格式，共约 1.8 万行
- 附带可引用的同行评审论文与 DOI

## 适用场景

- 训练或评估日志中的漏洞扫描检测规则
- 研究 XSS 与 SQLi 攻击请求在访问日志中的特征
- 信息安全教学与实验复现

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: # The apache-http-logs Dataset Description
> L24: This dataset contains Apache HTTP Server access logs recorded while three widely used web vulnerability scanners sc
> L33: |File|Scanner|Log lines|

## 星数曲线

```mermaid
xychart-beta
    title "ocatak/apache-http-logs 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-04"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2026-12-04 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `f77de6f8444a` · [字段定义](../../DATASET.md)*
