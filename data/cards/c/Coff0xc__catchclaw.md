# Coff0xc/catchclaw

⭐ 35 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Coff0xc/catchclaw) · [官网](https://github.com/Coff0xc/catchclaw) · 个人维护

**自托管 AI/LLM 平台的授权安全评估工具箱**

Go 编写的单二进制评估工具，针对自托管 AI 基础设施（聊天 UI、agent 平台、推理服务器、向量数据库、MLOps 控制台）执行授权安全评估：端口扫描与关键词指纹识别目标，探测默认凭据、未授权 API 与 CVE 形态检查，执行跨阶段传递令牌的多级链，输出 JSON/HTML/Markdown/SARIF 报告与 Mermaid 攻击图。含 408 个模块、26 个平台档案、ATT&CK 映射 DAG、Nuclei 模板、OSINT、MCP 服务器与 Go SDK。所有目标均需书面授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 408 个注册模块（101 手写 exploit、264 HTTP 检查、43 状态传递链）
- 26 个平台档案覆盖聊天/推理/MLOps/向量数据库
- 置信分级评分（confirmed 与 signal）与基线对比、CI 门禁
- 内置 Nuclei 模板执行、本地 OOB 验证器与 skillscan 供应链扫描

## 适用场景

- 对自部署的 Dify/Open-WebUI/Ollama 等平台做授权渗透评估
- 以 CI 门禁方式在流水线中检查新增或升级的安全发现
- 扫描本地技能/插件包的供应链风险（隐藏 Unicode、凭据路径等）
- 通过 MCP 将扫描能力接入 AI 助手

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  Authorized security assessment for self-hosted AI / LLM platforms
> L32: CatchClaw is a **single-binary assessment toolkit** for self-hosted AI infrastructure: chat UIs, agent platforms, i
> L34: On an authorized target it can:

## 星数曲线

```mermaid
xychart-beta
    title "Coff0xc/catchclaw 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-21", "2026-12-22"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-27 33 → 2026-12-22 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7f30d33e4c66` · [字段定义](../../DATASET.md)*
