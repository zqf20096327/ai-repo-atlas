# qrcode-ai-com/qrcode-barcode-scanner-dify

⭐ 3 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/qrcode-ai-com/qrcode-barcode-scanner-dify) · [官网](https://qrcode-ai.com/en-US/qr-code-scanner/integrations/dify) · 组织维护

**Dify 插件与工作流模板：从用户上传图片中读取二维码与条形码**

为 Dify 提供的插件，添加一个 Scan QR codes and barcodes 工具：接收用户上传的 PNG/JPEG/WebP/GIF 图片，输出每个码的解码文本、数量、时间限制标志及完整报告（格式与位置）。支持 QR、Data Matrix、Aztec、EAN-13、Code 128 等 4 大类格式；提供 fast/full/frame 三种扫描档位和 0–60000ms 预算参数。插件不调用模型、无需 API key、不上传图片到外部服务；附工作流模板与错误码说明。可通过 Marketplace 安装，离线环境可用 Dify 插件守护进程命令行打包安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个工具读取 QR、Data Matrix、Aztec、EAN-13、Code 128 等 20 余种码制
- 无模型、无 API key、图片不外传，本地插件运行时内解码
- fast/full/frame 扫描档位与 budget_ms 时间预算参数
- 附成品工作流模板与 If/Else 节点处理 count=0 的指引

## 适用场景

- 在 Dify 工作流中自动解码用户上传图片里的二维码
- 让 Dify agent 根据用户上传的图片调用扫码工具
- 自托管 Dify 无法访问 Marketplace 时离线安装插件

## 场景标签

 · 领域:数据采集/自动化工具

## 证据(README 行号)

> L9: Read the QR codes and barcodes in an image from a Dify workflow or agent. The plugin adds one tool: give it the imag
> L15: In Dify, open **Plugins › Marketplace**, search for **QR Code & Barcode Scanner** and select **Install**. It is on 

## 星数曲线

```mermaid
xychart-beta
    title "qrcode-ai-com/qrcode-barcode-scanner-dify 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `864bd20f4d3e` · [字段定义](../../DATASET.md)*
