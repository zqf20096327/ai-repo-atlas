# PaddlePaddle/PaddleAPITest

⭐ 10 · Python · 推送 2026-12-11 · [GitHub](https://github.com/PaddlePaddle/PaddleAPITest) · 组织维护 · 中文 README

**面向 PaddlePaddle 开发者的 API 配置驱动测试框架**

将 PaddlePaddle API 调用序列化为文本形式的 api config，统一执行可用性检查、Paddle/Torch 跨框架精度比较、重复稳定性、CINN、GPU 性能、大 Tensor 与 0-size Tensor 等测试。提供 engineV4/engineV2 两个运行入口，支持多 GPU worker、checkpoint 断点续跑、按错误分类复测、结构化日志、单 API dump 和 compute-sanitizer 调试。配置可由 Paddle Trace API 或 api_tracer 工具采集，面向 Paddle 框架的开发与测试人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- API 调用序列化为 api config，批量文件与 glob 运行
- Paddle/Torch 等价转换与跨框架前向/梯度精度比较
- checkpoint 续跑与按 pass/oom/timeout 等分类一键复测
- GPU mode 动态显存管理与双卡 accuracy 模式

## 适用场景

- 升级 Paddle 版本后批量回归测试 API 精度与稳定性
- 从业务代码采集 API 调用序列生成测试配置集
- 定位 CUDA 非法访存、race 等底层错误
- 对比 Paddle 与 Torch 算子 GPU 性能

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: PaddleAPITest 是面向 PaddlePaddle API 的配置驱动测试框架。它将真实业务、Paddle CI/CE 和专项场景中的 API 调用序列化为 `api config`，统一执行 API 可用性、Paddle
> L19: - Linux、Python 3.10+、CUDA 13.0
> L105: |`--paddle_only=True`|执行 Paddle API，检查配置解析和 Paddle 支持情况|


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `2bdf1a2d5083` · [字段定义](../../DATASET.md)*
