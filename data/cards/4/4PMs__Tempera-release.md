# 4PMs/Tempera-release

⭐ 25 · Python · 推送 2026-12-13 · [GitHub](https://github.com/4PMs/Tempera-release) · 组织维护

**自托管的 AI 安全评估平台：Agent 攻击、人工管控、证据验证**

自托管平台，在用户控制下执行 AI 驱动的安全评估：Agent Runtime 在批准的范围内规划并执行评估任务，Console 管理运行生命周期、Rules of Engagement、审批与报告，独立 Gateway 收集与 Agent 声明分离的封存证据，无证据或验证失败的结论予以保留。提供实时观测的 Console 界面、CWE 分类发现项与攻击面图。通过 Docker Compose 部署，目前文档化的宿主路径为 Windows 10/11 x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rules of Engagement 限定目标范围，危险操作经人工审批后执行
- 独立 Gateway 收集封存证据，无证据则结论保留
- Console 实时流式观测 Agent 的模型调用与工具调用
- 发现项按 CWE 分类并与证据关联，支持报告生成

## 适用场景

- 对已获明确授权的目标执行 AI 红队评估
- 在人工审批管控下运行渗透测试 Agent
- 为安全评估结果保留可验证的独立证据链

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  AI 기반 보안 평가를 사용자 통제 아래 수행하는 자체 호스팅 플랫폼입니다.
> L93: |🤖 **AI 기반 평가**|설정 가능한 모델과 범위가 제한된 Agent Runtime|

## 星数曲线

```mermaid
xychart-beta
    title "4PMs/Tempera-release 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-12-13 23 → 2026-12-17 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ed9bbe6fd9f4` · [字段定义](../../DATASET.md)*
