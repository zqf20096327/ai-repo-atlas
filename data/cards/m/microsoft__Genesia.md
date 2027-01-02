# microsoft/Genesia

⭐ 14 · HTML · MIT · 推送 2026-12-22 · [GitHub](https://github.com/microsoft/Genesia) · 组织维护

**给产品团队的 Persona Agent 合成用户研究 SDK/CLI**

Genesia 提供 Python SDK 与 CLI，将 Persona Agents、产品环境与研究任务连接起来，在产品生命周期各阶段运行合成用户研究。支持三种研究模式：画像问卷、固定录像/帧序列评审、Persona 直接操作隔离的实时原型；产出带证据链接的报告，结论可回溯到原始回答。要求 Python 3.11+、图像能力强的 OpenAI 兼容模型与 API key，本地运行，无托管服务；README 明确其为 Alpha 软件，合成结果不构成人类验证或因果 A/B 结论。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三种研究模式：问卷、录像评审、实时原型操作
- 报告结论可回溯至原始回答与证据
- 内置公共 fictional Persona 池（global-digital-100）
- 发送画像/材料/截图前需显式授权权限

## 适用场景

- 在产品存在前探索需求与偏好
- 让 Persona 对比两个原型设计并生成报告
- 复用 Persona、环境与任务组合可重复研究

## 场景标签

 · 领域:用户研究/产品决策工具

## 证据(README 行号)

> L15: Its Python SDK and CLI connect **Persona Agents, product environments and research tasks**
> L51: - Run the complete A/B case locally: let Persona Agents operate the bundled prototype, answer the comparison questi

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Genesia 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-12-17 10 → 2027-01-02 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2b54974f87f5` · [字段定义](../../DATASET.md)*
