# matematicsolutions/patron

⭐ 18 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/matematicsolutions/patron) · [官网](https://matematicsolutions.com) · 组织维护

**律所本地优先 AI 工作台：案卷不出机、带可验证审计链**

面向单个律师的 Electron 桌面应用（Mike 的 fork），案卷默认存于本机 SQLite，另提供 Postgres+MinIO 服务器模式。核心机制：对案例文件聊天时用本地改述判别器给引用打绿/黄/红三色可信度标记；20 个 MCP 连接器接入波兰与欧盟法律数据源并内置离线欧盟合规语料；本机逐页识别扫描 PDF；表格化合同审查、Word 修订式文档编辑、诉状起草流程；哈希链+Merkle 根审计轨迹随 ZIP 自带独立校验器；云端模型调用前做人名/PESEL 等令牌化掩码与出站检查；agent 写操作默认人工审批。限制：面向单用户单机，非签署的安装包，掩码器非保证匿名化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引用三色可信度标记由本地改述判别器决定，不经云端
- 哈希链+Merkle 根审计轨迹，导出 ZIP 自带浏览器/Python 校验器
- 20 个 MCP 法律连接器（含 7 个波兰/欧盟源与 13 国 ELI 连接器）与离线合规语料
- 本机扫描 PDF 识别与云端调用前的 PII 掩码、特权事务强制本地模型

## 适用场景

- 在本机检索、问答与起草时保持案卷数据不出机器
- 批量合同按自定义列提取答案并附原文引用与置信度
- 向法院/监管方提交可独立验证的模型交互审计记录
- 特权事务默认锁定本地模型并记录解锁同意

## 场景标签

`文档问答` `AI 写作` `OCR` · 领域:内容生成

## 证据(README 行号)

> L11: > **A local-first, self-hosted AI workspace for a law firm.** A single-user desktop
> L28: - **Chat over the case files** with a colour badge next to every citation from your own documents:
> L58: - **Bring your own model** - a local Ollama model, or Gemini, Claude or OpenRouter with your own key,

## 星数曲线

```mermaid
xychart-beta
    title "matematicsolutions/patron 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-19", "2026-12-25"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-26 16 → 2026-12-25 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `306cc3590eb2` · [字段定义](../../DATASET.md)*
