# myc0576/SmartMoney-Cub

⭐ 26 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/myc0576/SmartMoney-Cub) · 个人维护 · 中文 README

**面向个人交易者与 AI agent 的只读交易复盘与规则演进工具**

本地优先的交易日志与复盘引擎：导入成交记录（CSV/TSV/XLSX/PDF，可选本地 OCR），用 Decimal FIFO 重建持仓片段，做七维归因、点时科学评估与 Triple Barrier 结果模拟；核心零第三方依赖、无内嵌 LLM、离线运行，沙箱捕获证据包并支持 Ed25519 签名。Challenger 规则先在 Shadow 观察沉默运行，升级或回滚需人工签署确认。通过 CLI skill 接入 codex/claude/deepseek-harness 等 agent，仅 18 个 JSON 命令且禁止直接访问 SQLite 与凭据。无下单、撤单与荐股功能，明确声明不提供投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 秒成交清单体检：七维归因矩阵，缺证据的指标留空
- 点时评估 v2：13 个溯源字段，Triple Barrier 结果模拟，区分过程质量与结果质量
- 沙箱证据包 + sha256 封存 + 可选 Ed25519 签名，SQLite 任务账本记录恢复检查点
- agent 经 CLI skill 接入（18 个 JSON 命令），Champion 变更需人工签署确认

## 适用场景

- 导入券商成交记录做结构化复盘与归因
- 让 AI agent 提出 Challenger 规则并经人工审批演进
- 团队用 Postgres 自托管多租户交易日志

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L90: - **Original files stay within the local workbench or your chosen tenant deployment.** Local import and OCR keep ra
> L29: 4. **CLI-only agent integration and MycEvo export.** Install the skill with `smcub skill install --target codex`, o

## 星数曲线

```mermaid
xychart-beta
    title "myc0576/SmartMoney-Cub 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-22 26 → 2026-12-21 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `8d79dd4dceca` · [字段定义](../../DATASET.md)*
