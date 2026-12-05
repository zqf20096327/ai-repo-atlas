# DemonGatanjieu/Anomalous_Model_Browser

⭐ 265 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/DemonGatanjieu/Anomalous_Model_Browser) · 个人维护 · 中文 README

**ComfyUI 本地伴侣：模型资产整理、哈希修缺与 MCP AI 工作台**

以 ComfyUI 扩展形式提供的纯本地伴侣工具，不添加自定义节点。核心功能：按 SHA-256 哈希在 Civitai 匹配模型元数据与封面、读取 safetensors/gguf 文件头识别模型类型与基础模型、一键修复因移动/改名导致的缺失模型节点、按提示词等条件检索图库并回拖工作流、画布存档对比与分镜任务单。可选 MCP AI 副驾驶让云端 LLM 操控画布，带隐私模式与 Activity 撤销记录；本体不加载 AI 模型、不占显存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零自定义节点：画布保持标准 ComfyUI，导出 PNG 在无此插件的机器可正常打开
- SHA-256 指纹匹配 Civitai：识别真实标题、封面、触发词，一键还原缺失模型
- 离线文件头检测识别 25+ 新架构（Flux.2/Qwen 2.1/Z-Image 等）
- MCP AI 副驾驶贴边画布，改动有 Activity 日志与一键 Undo，隐私模式保持本地

## 适用场景

- 下载的模型文件名看不懂，想自动归类并看到封面与触发词
- 工作流打开一片红色 missing-node，想按指纹一键找回模型
- 找回某张旧图当时的生成参数与完整工作流
- 让 MCP 客户端里的 LLM 帮忙搭建和整理 ComfyUI 节点图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L4: *A 100% local companion for ComfyUI's everyday chores — zero custom nodes, zero VRAM.*
> L28: **Not another WebUI, not a replacement for ComfyUI — just ComfyUI made easier to use.**
> L61: Want a cloud LLM (Claude, Cursor, Antigravity, or other MCP apps) to help wire, organize, and explore ComfyUI route

## 星数曲线

```mermaid
xychart-beta
    title "DemonGatanjieu/Anomalous_Model_Browser 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 117 --> 278
    line [154, 130, 191, 195, 198, 199, 200, 204, 205, 208, 211, 212, 215, 217, 218, 220, 228, 235, 236, 238, 241, 245, 249, 254, 260, 265]
```

2026-11-02 154 → 2026-12-05 265（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `129c833eca25` · [字段定义](../../DATASET.md)*
