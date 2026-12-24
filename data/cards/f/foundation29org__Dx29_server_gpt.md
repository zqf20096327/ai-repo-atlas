# foundation29org/Dx29_server_gpt

⭐ 12 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/foundation29org/Dx29_server_gpt) · 组织维护

**面向医生的 LLM 鉴别诊断 API 服务**

Node.js/Express 编写的 API 服务，部署于 Azure，接收症状描述并调用 LLM 生成可能的疾病列表及进一步鉴别所需的信息。定位为专业人员的诊断决策支持工具，README 明确声明不可替代医生判断。仓库提供 npm 安装运行、env 配置文件说明、公开 OpenAPI 契约及 Swagger UI 查看入口；另附评测方法与结果的独立仓库和文章。Web 客户端在另一仓库维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从症状描述生成可能疾病列表与补充检查建议
- 公开 OpenAPI 契约并提供 Swagger UI 校验入口
- 提供独立评测仓库与关联文章说明评估方法
- 明示为支持工具、不可替代医疗判断的使用边界

## 适用场景

- 根据患者症状描述生成鉴别诊断参考列表
- 为医疗机构集成 AI 诊断支持 API
- 查阅鉴别诊断模型的评测方法与结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L4: DxGPT is a diagnostic decision support tool based on advanced AI language models. From a description of symptoms it 
> L6: This repository is the API (Node.js / Express). The web client lives here: DxGPT client.

## 星数曲线

```mermaid
xychart-beta
    title "foundation29org/Dx29_server_gpt 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-21 12 → 2026-12-24 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `dd93b32dd596` · [字段定义](../../DATASET.md)*
