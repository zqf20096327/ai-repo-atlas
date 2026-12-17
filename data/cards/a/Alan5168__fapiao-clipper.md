# Alan5168/fapiao-clipper

⭐ 18 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Alan5168/fapiao-clipper) · [官网](https://i.laoli.site) · 个人维护 · 中文 README

**中国发票自动识别与报销管理工具，个人与小微企业用**

面向中国个人报销与小微企业财务的发票处理工具：自动从邮箱附件、链接与本地目录收票；数字 PDF/OFD 走本地文本解析，扫描件/图片默认调用 OpenAI 兼容云端视觉 API，MLX 本地 OCR 作为可选离线兜底；提供二维码核对、发票验真与风险预警、费用分类、Excel 报销明细与合并 PDF 导出，并附带 Streamlit Web UI、无状态云端 API 与 Streamable HTTP MCP 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分层识别链：本地文本层/OFD XML → 云端视觉 API → MLX 本地 OCR 兜底，二维码可校验关键字段
- 对接国税查验能力与本地规则，覆盖真伪、红冲、重复报销、抬头与金额阈值等检查
- 报销打包命令输出费用类别与异常清单（重复票、品名不符、缺行程单等）
- 提供 CLI、Streamlit Web UI、云端 REST API 与 MCP 工具

## 适用场景

- 自动扫描邮箱和本地目录，批量识别发票并导出报销 Excel
- 扫描件图片走云端视觉识别，数字票保持本地不上传
- 生成报销合规包并只查看需要人工核对的异常票据
- 通过 MCP 把发票解析能力接入 agent 工作流

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L131: |2|**OpenAI 兼容云端视觉**（默认）|扫描件/图片或文本置信度不足|走你的 Ark/硅基等额度|
> L204: - **视觉识别（默认）**：任意 OpenAI-compatible 多模态 API（火山引擎方舟 / 硅基流动 / 自定义）

## 星数曲线

```mermaid
xychart-beta
    title "Alan5168/fapiao-clipper 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-16 17 → 2026-12-17 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4ce91272f8f2` · [字段定义](../../DATASET.md)*
