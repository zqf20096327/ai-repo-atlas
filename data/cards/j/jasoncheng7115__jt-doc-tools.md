# jasoncheng7115/jt-doc-tools

⭐ 257 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**给企业自架的 PDF/Office 文件处理平台，整合 55 个工具**

自架式 PDF 与 Office 文件处理平台，工具覆盖合并/拆分/转档、浮水印、表单填写与用印、OCR 辨识、去识别化、电子发票处理、差异比对、逐句与整档翻译、公文撰拟等 55 项。企业功能含本机/LDAP/AD 认证、SSO（OIDC/SAML）、RBAC、稽核记录、SIEM 转送、REST API 与 MCP 接口。LLM 为可选能力：段落重排、LLM 摘要、公文内容生成、发票判读等场景才调用模型；多数工具不需 AI。资料不上云，Linux/macOS/Windows 单机或内网多人使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55 个工具覆盖 PDF/Office 全流程处理
- 企业功能：LDAP/AD/SSO 认证、RBAC、稽核记录、SIEM 转送
- OCR 双引擎（EasyOCR/Tesseract），支持外部 GPU 识别服务器部署
- MCP 接口供 Claude Code/Codex/OpenCode 调用非 LLM 工具

## 适用场景

- 机关企业内网自架文件处理与公文电子化环境
- 扫描件批量 OCR 与可搜尋化
- 表单套印、用印审批流程与骑缝章防抽换
- 发票/名片/乘车证明批量辨识与报帐整理

## 场景标签

`OCR` `文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，55 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L30: > 企業功能：**本機 / LDAP / AD 多領域認證**、**SSO 單一登入**(OIDC + SAML，可接 M365 / Google / Keycloak)、**RBAC 角色權限**、**稽核記錄**、**SIEM
> L120: - **OCR 文字辨識** — 掃描 PDF / 圖片跑 OCR 後變可搜尋、可滑鼠選取複製（同 macOS 預覽程式 Live Text 概念）；雙引擎（**EasyOCR** 預設，中日韓辨識準確度高；**Tesserac

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-doc-tools 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-17", "2026-12-24", "2026-12-27", "2026-12-30"]
    y-axis "stars" 250 --> 258
    line [251, 253, 254, 255, 257, 257]
```

2026-12-01 251 → 2026-12-30 257（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `75d324ab341a` · [字段定义](../../DATASET.md)*
