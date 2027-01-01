# Einzieg/ComfyUI-custom-api

⭐ 10 · Python · MIT · 推送 2026-09-22 · [GitHub](https://github.com/Einzieg/ComfyUI-custom-api) · 个人维护

**把自有模型 API 接入 ComfyUI 工作流的节点插件**

一个 ComfyUI 自定义节点插件：通过管理面板配置多个供应商（Base URL、API Key、鉴权、超时并发），自动发现或手动添加模型，并按 JSON/表单/multipart 定制请求模板；提供文本/识图、图像生成/编辑、参数组合三类节点直接嵌入工作流。密钥与工作流配置分开存储，导出不包含密钥；调用 API 不需下载本地模型权重。通过 Comfy Registry、ComfyUI-Manager 或 GitHub Release 安装，已验证环境为 ComfyUI 0.35.0 / Python 3.13。当前不支持视频、音频、流式文本等接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 供应商管理面板：自定义名称、LobeHub 图标、Base URL、API Key 与鉴权方式
- 可编辑请求模板：JSON/表单/multipart，自定义路径、Header、Query 与响应提取
- 三类 API 节点（文本/识图、图像生成/编辑、参数串联）嵌入 ComfyUI 工作流
- 密钥独立保存在 user/__custom_api/secrets.json，工作流导出不含密钥

## 适用场景

- 在 ComfyUI 工作流中调用自建或第三方模型 API 生图与识图
- 统一管理多个模型供应商并在同一面板搜索、分组模型
- 对接非标准 HTTP 接口：复制模板后按供应商文档修改请求与响应映射

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5:  把自己的模型 API，接进 ComfyUI 工作流。
> L14: 通过顶部管理面板配置供应商、发现模型、编辑请求格式，再用节点完成**文本、识图、生图和图片编辑**。支持简体中文 / English，调用 API 无需下载本地模型权重。
> L27: |**工作流节点**|文本 / 识图、图像生成 / 编辑、可串联的 JSON 参数节点|

## 星数曲线

```mermaid
xychart-beta
    title "Einzieg/ComfyUI-custom-api 星数(近 4 点)"
    x-axis ["2026-10-18", "2026-10-24", "2026-12-28", "2027-01-01"]
    y-axis "stars" 6 --> 11
    line [7, 8, 10, 10]
```

2026-10-18 7 → 2027-01-01 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1a79ba229690` · [字段定义](../../DATASET.md)*
