# jasoncheng7115/jt-doc-tools

⭐ 260 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**自架开源的 PDF/Office 文档处理平台，55 个工具整合**

单机或内网自架的文档处理平台，整合 55 个工具：合并/拆分/旋转、转档、OCR、去识别化、差异比对、水印、电子发票、名片识别等。企业功能含本机/LDAP/AD 认证、SSO、RBAC、审计记录、REST API 与 MCP 接口。部分工具以 LLM 为可选增强（会议摘要、公文撰拟、OCR 校正），多数工具不依赖模型；部分工具需 OxOffice/LibreOffice 引擎。提供 Linux/macOS 一行脚本安装与 Windows 安装包。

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

- 55 个工具覆盖 PDF/Office 填单用印、转档、OCR、去识别化等场景
- 企业功能：LDAP/AD 认证、SSO（OIDC+SAML）、RBAC、审计记录、SIEM 转送
- OCR 双引擎（EasyOCR/Tesseract），支持外部 GPU 识别服务器部署
- 提供 MCP 接口供 Claude Code/Codex/OpenCode 调用工具

## 适用场景

- 内网自架文档处理服务给多人使用
- 公文拟稿、收发文登记与电子公文交换打包
- 扫描件 OCR 与可搜尋化、证件扫描拼合
- 批量去除文档中的身份证/电话/账号等敏感信息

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
    x-axis ["2026-12-04", "2026-12-17", "2026-12-24", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 252 --> 261
    line [253, 254, 255, 257, 260, 260]
```

2026-12-04 253 → 2027-01-02 260（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `8a2d9e9363f1` · [字段定义](../../DATASET.md)*
