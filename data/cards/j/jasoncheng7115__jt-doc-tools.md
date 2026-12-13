# jasoncheng7115/jt-doc-tools

⭐ 253 · HTML · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**自架开源的 PDF/Office 文件处理平台，55 个工具供企业与个人使用**

自托管的整合式文件处理平台，将填单用印、水印、合并拆分、转档、扫描拼合、去识别化、OCR、差异比对、逐句翻译、电子发票处理等 55 个工具集成在同一 Web 界面。企业功能包括本机/LDAP/AD 认证、SSO（OIDC+SAML）、RBAC、审计记录、SIEM 转送与 REST API。LLM 仅用于部分工具的可选功能（公文撰擬、会议摘要、OCR 校正等），核心文档处理不依赖 AI。不上云，数据留在本机，支持三平台单机或内网多人使用。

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

- 55 个 PDF/Office 工具整合于同一自托管 Web 平台
- 本机/LDAP/AD 认证、SSO、RBAC、审计与 SIEM 转送等企业功能
- OCR 双引擎（EasyOCR 默认、Tesseract 备援），支持外部 GPU 识别服务器
- MCP 接口供 Claude Code / Codex / OpenCode 调用非 LLM 工具

## 适用场景

- 企业内部自架文件处理平台，处理用印、转档、去识别化等流程
- 台湾公文撰擬、电子发票与乘车证明报帐整理
- 扫描 PDF 与图片的批量 OCR 转可搜索文本
- 内网环境多人共用文件工具并保留审计记录

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，55 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L30: > 企業功能：**本機 / LDAP / AD 多領域認證**、**SSO 單一登入**(OIDC + SAML，可接 M365 / Google / Keycloak)、**RBAC 角色權限**、**稽核記錄**、**SIEM
> L120: - **OCR 文字辨識** — 掃描 PDF / 圖片跑 OCR 後變可搜尋、可滑鼠選取複製（同 macOS 預覽程式 Live Text 概念）；雙引擎（**EasyOCR** 預設，中日韓辨識準確度高；**Tesserac

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-doc-tools 星数(近 4 点)"
    x-axis ["2026-11-14", "2026-11-18", "2026-12-03", "2026-12-13"]
    y-axis "stars" 249 --> 254
    line [250, 251, 253, 253]
```

2026-11-14 250 → 2026-12-13 253（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `b6003bf7ac9d` · [字段定义](../../DATASET.md)*
