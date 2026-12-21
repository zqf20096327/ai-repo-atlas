# scottstirling/pi2llm

⭐ 19 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/scottstirling/pi2llm) · [官网](https://scottstirling.github.io/pi2llm/) · 个人维护

**PixInsight 脚本：接入 LLM 分析天文图像并给处理建议**

以 PJSR 脚本形式将本地或云端 LLM 接入 PixInsight 工作区，读取选中图像的元数据、测量数据、FITS 头与实时处理历史，向 OpenAI 兼容 API 发送请求，返回下一步处理建议、图像数据解释与成品描述；2.0 版支持将非线性图像快照缩放后发给视觉模型做分析。通过 Feature Scripts 手动注册运行，需自备 LLM 服务端；API token 以明文保存在配置 JSON 中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取图像元数据、天测数据、FITS 头与处理历史构建上下文
- 支持 OpenAI 兼容 API 端点的本地/云端 LLM 配置
- 视觉分析：图像快照 Base64 编码后随 JSON POST 发送（可按需缩放）
- 配置可保存/加载为 .pi2llm.json 文件

## 适用场景

- 在天文图像处理中获得针对当前图像的下一步操作建议
- 为完成的深空作品生成目标与处理流程描述
- 用视觉模型分析非线性图像的处理效果

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: **LLM Assistant for PixInsight** is a script that integrates a local or cloud-based Large Language Model (LLM) direc
> L53: 2. **An LLM Server (Local or Cloud):** You must have access to an LLM that provides an OpenAI-compatible API endpoi

## 星数曲线

```mermaid
xychart-beta
    title "scottstirling/pi2llm 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-02", "2026-12-21"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-22 17 → 2026-12-21 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `12c839f796da` · [字段定义](../../DATASET.md)*
