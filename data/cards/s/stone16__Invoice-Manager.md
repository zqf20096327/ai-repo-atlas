# stone16/Invoice-Manager

⭐ 62 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/stone16/Invoice-Manager) · 个人维护 · 中文 README

**自部署发票管理与报销工作台：OCR+AI 双引擎识别与查重**

面向个人报销、小微企业财务与 NAS 玩家的自部署发票管理工具。核心流程：上传 PDF/JPG/PNG 发票后，数电 PDF 直接读取矢量文字层，图片扫描件用本地 PaddleOCR 识别，可选接入 Vision LLM 做双引擎交叉校验；基于 20 位全电发票号查重防重复报销；按报销集导出 3-Sheet Excel、合并 PDF 与原件 ZIP。支持 Docker Compose 部署于群晖/绿联/威联通/飞牛 NAS，提供 amd64/arm64 双架构镜像；不配置任何 API Key 也可纯离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 PaddleOCR + Vision LLM 双引擎字段级交叉校验，差异标红定位
- 20 位全电发票号精确查重，PDF 与截图混传可拦截
- 3-Sheet 报销单 Excel、合并打印 PDF 与规范命名原件 ZIP 一键导出
- 纯离线模式：不填 API Key，数据不出本机

## 适用场景

- 月底整理个人报销发票，自动生成财务可收单的报销单
- 小微企业按月组建报销集并排查重复报销
- 在 NAS 上私有化保存发票记录与原件，不传第三方云端

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: 一款面向个人报销、小微企业财务与 NAS 玩家的开源发票管理工具：本地 PaddleOCR + AI 视觉大模型（Vision LLM）双引擎交叉核验，20 位全电票号防重，一键导出标准财务报销单 Excel、合并打印 PDF 与归
> L31: - **不想为了整理几十张发票去买按张计费的商业软件**：MIT 开源协议，不填 API Key 也能纯离线运行。
> L73: |**零成本离线方案**|**纯本地 OCR 模式（免费离线）**|不填任何 API Key，数电 PDF 矢量提取 + 本地 PaddleOCR 识别，数据完全不出本机|

## 星数曲线

```mermaid
xychart-beta
    title "stone16/Invoice-Manager 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 56 --> 64
    line [57, 58, 59, 62, 63, 62]
```

2026-11-30 57 → 2026-12-12 62（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `e5ee5333462e` · [字段定义](../../DATASET.md)*
