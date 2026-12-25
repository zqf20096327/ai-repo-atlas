# jasoncheng7115/jt-doc-tools

⭐ 255 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/jasoncheng7115/jt-doc-tools) · [官网](https://jasoncheng7115.github.io/jt-doc-tools/) · 个人维护 · 中文 README

**给企业/机关的自架式 PDF 与 Office 文件处理平台，55 个工具整合**

自架、开源（AGPL v3）的整合式 PDF/Office 文件处理平台，提供 55 个工具：合併拆分、转档、OCR、去识别化、印章与用印申请、电子发票、逐句翻译等，另有企业功能如 LDAP/AD 认证、SSO、RBAC、稽核记录、REST API 与 MCP 接口。部分工具接入 LLM（公文撰拟、摘要、OCR 校正），标需 OxOffice/LibreOffice 的工具由安装脚本自动装齐；不上云，支持 Linux/macOS/Windows 单机或内网站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55 个文件处理工具整合于单一自架平台
- 企业功能：本机/LDAP/AD 认证、OIDC+SAML SSO、RBAC、稽核记录、SIEM 转送、REST API
- OCR 双引擎（EasyOCR 默认、Tesseract 备援），支持外部 GPU 识别服务器
- MCP 接口供 Claude Code / Codex / OpenCode 调用非 LLM 工具

## 适用场景

- 内网环境为多人架设文件处理与用印流程站点
- 公文撰拟与会议逐字稿摘要的辅助生成
- 扫描 PDF 批量 OCR 并做敏感资料去识别化
- 台湾电子发票与报帐单据批量整理导出

## 场景标签

`OCR` `文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L28: > 整合式 PDF / Office 文件處理平台，55 個工具整合解決：**填單用印**、**浮水印**、**多頁合併 / 拆分 / 旋轉 / 整理**、**轉檔**、**掃描拼合**、**去識別化**、**字數統計**、**註
> L120: - **OCR 文字辨識** — 掃描 PDF / 圖片跑 OCR 後變可搜尋、可滑鼠選取複製（同 macOS 預覽程式 Live Text 概念）；雙引擎（**EasyOCR** 預設，中日韓辨識準確度高；**Tesserac
> L151: > 標 [需 OxOffice/LibreOffice] 的工具會用到 OxOffice / LibreOffice（OxOffice 優先，OSSII 維護的台灣本地化 fork，CJK 支援更好）。其他 28 個工具只處理 

## 星数曲线

```mermaid
xychart-beta
    title "jasoncheng7115/jt-doc-tools 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-17", "2026-12-24", "2026-12-25"]
    y-axis "stars" 250 --> 256
    line [251, 253, 254, 255, 255]
```

2026-11-26 251 → 2026-12-25 255（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `ee48ddb20a2f` · [字段定义](../../DATASET.md)*
