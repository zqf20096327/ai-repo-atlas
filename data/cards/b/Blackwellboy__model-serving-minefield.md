# Blackwellboy/model-serving-minefield

⭐ 184 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Blackwellboy/model-serving-minefield) · 组织维护

**LLM 推理服务链路陷阱登记册：按症状定位测量错误**

收录 189 条 LLM serving 链路故障条目（chat template、tool parser、reasoning 字段、量化 kernel 路径、KV 分配、评测 harness 等），每条以症状开头，说明成因、出处、检查方法与修复方式。条目带来源状态标签（本仓库复现/贡献者测量/他人报告/测试中等）区分可信度。附 pipx 安装的 msmf 命令行工具：按症状描述匹配陷阱、离线扫描配置文件与日志，133 条陷阱有自动检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 189 条症状优先的故障条目，含检查与修复方法
- 条目状态闭集标签区分是否独立复现
- msmf CLI 离线匹配症状并扫描 compose/模型 config/日志
- 133/189 条陷阱具备至少一项自动检查

## 适用场景

- 模型变慢、输出空白或工具失效时排查是否为链路问题
- 发布 benchmark 数字前核验 prompt 装配与版本信息
- 用 scan 工具离线检查自己的启动配置与评测结果

## 场景标签

`模型评测` `推理引擎` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L7: This is a registry of those faults: **All 189 entries** lead with what you see, then
> L48: 133 of the 189 traps have at least one automatic check

## 星数曲线

```mermaid
xychart-beta
    title "Blackwellboy/model-serving-minefield 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 177 --> 185
    line [178, 179, 180, 182, 183, 184, 184]
```

2026-12-03 178 → 2027-01-02 184（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `3e96d87a0e11` · [字段定义](../../DATASET.md)*
