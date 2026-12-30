# ShaddockNH3/MediMeowtAgent

⭐ 32 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ShaddockNH3/MediMeowtAgent) · 个人维护 · 中文 README

**面向门诊候诊阶段的多模态预问诊 Agent 系统**

由课程项目演化为的预问诊辅助系统，前端 Vue 3、后端 FastAPI、AI 服务走 gRPC，问诊流用 LangGraph 编排。机制上采用三层守卫：隐私脱敏、L1 确定性急危规则、可选 L2 本地 4B 守卫模型（mediguard-mini-4b-grpo）与 L3 云端主模型复核；12 个科室 SKILL.md 按需加载驱动追问流程，输出可溯源的 SOAP 摘要，Plan 栏留白给医生。明确定位为信息采集与风险提示，不输出确诊、处方或剂量。提供 Docker 一键部署、macOS 4-bit Metal 守卫脚本与本地源码开发路径，JWT 鉴权、SSE 流式回复、附件上传与医生接诊队列齐全。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层纵深安全守卫：脱敏 → 0ms L1 急危规则 → 可选 L2 本地 4B 守卫 → L3 云端复核
- 12 个科室 SKILL.md 按需加载，含快捷选项、错科识别、避免重复追问
- 多模型热配置：智谱 GLM、DeepSeek、本地 Ollama/vLLM/MLX，守卫模式可热切换
- 医患双端工作台：JWT 鉴权、SSE 流式、附件上传、双栏溯源 SOAP 签署

## 适用场景

- 门诊预约与候诊阶段帮患者结构化整理症状信息
- 生成可溯源 SOAP 摘要供医生接诊前参考
- 在误挂普通门诊时提示急危红旗
- 后台测试并热切换分诊守卫模型与模式

## 场景标签

`RAG` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L23: MedMind 是面向普通门诊预约与候诊阶段的预问诊辅助系统，用 Vue 3、FastAPI、gRPC/Protobuf 和 LangGraph 构建。它帮患者理清症状、生成可溯源的 SOAP 摘要，并在误挂普通门诊时兜住急危红旗
> L34: - **三层纵深安全守卫**：隐私脱敏 → 0ms L1 确定性急危规则 → 可选 L2 MediGuard-Mini 前置分诊（默认 `ShaddockNH3/mediguard-mini-4b-grpo`）→ L3 云端主模型

## 星数曲线

```mermaid
xychart-beta
    title "ShaddockNH3/MediMeowtAgent 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-28", "2026-12-30"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-17 31 → 2026-12-30 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `edc541055536` · [字段定义](../../DATASET.md)*
