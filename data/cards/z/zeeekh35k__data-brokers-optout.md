# zeeekh35k/data-brokers-optout

⭐ 278 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/zeeekh35k/data-brokers-optout) · [官网](https://zeeekh35k.github.io/data-brokers-optout/) · 个人维护

**向数据经纪人批量发送个人信息删除请求的本地 CLI**

一个 Python 命令行工具，用于向多个数据经纪人批量发送 opt-out / 删除请求；内置 GDPR 与 CCPA 请求模板，跟踪各经纪人的回复与拖延情况。声明在本地运行，个人数据不离开用户机器。安装方式为 git clone 源码后直接以 python -m 运行，许可证为 MIT。README 未说明具体覆盖哪些经纪人站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 批量向多个数据经纪人发送 opt-out/删除请求
- 内置 GDPR / CCPA 请求模板
- 跟踪经纪人回复与处理进度
- 本地运行，个人数据不离开本机

## 适用场景

- 按 GDPR/CCPA 向数据经纪人批量提交个人数据删除请求
- 追踪哪些经纪人已回复、哪些在拖延
- 在本地环境处理隐私删除而不上传个人数据

## 场景标签

 · 领域:隐私/数据权利工具

## 证据(README 行号)

> L13: Automate personal-data removal requests to data brokers
> L18: - Runs locally — your personal data never leaves your machine

## 星数曲线

```mermaid
xychart-beta
    title "zeeekh35k/data-brokers-optout 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 277 --> 281
    line [280, 278]
```

2026-12-26 280 → 2026-12-27 278（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `f5b033daa797` · [字段定义](../../DATASET.md)*
