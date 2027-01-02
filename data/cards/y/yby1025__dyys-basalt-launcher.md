# yby1025/dyys-basalt-launcher

⭐ 6 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/yby1025/dyys-basalt-launcher) · 个人维护 · 中文 README

**Basalt 本地大模型的 Windows 便携启动控制面板**

为 Basalt 推理引擎配置的 Windows 本地控制面板，将启动器、引擎与 Python 运行时打包为便携目录，目标机器无需安装 Python 或 Basalt。功能覆盖 .basalt 模型扫描建档、多卡模式选择（peer/split/tensor/pool）、按模型家族的参数配置、预设一键复现、内置 Hugging Face 模型下载器（断点续传/整包队列/hf-mirror 镜像）以及引擎一键升级（支持回滚）。启动后提供本地聊天页与 OpenAI/Anthropic 兼容接口。启动器代码采用 PolyForm Noncommercial 许可，仅限非商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 便携包解压即用，目标机器无需安装 Python
- 图形面板管理 .basalt 模型、多卡模式与份额分配
- 内置模型下载器：断点续传、整包队列、hf-mirror 自动切换
- 引擎更新自动迁移配置并支持失败回滚

## 适用场景

- 在 Windows 上本地运行和切换 Basalt 格式大模型
- 多显卡机器上分配推理用的卡与份额
- 国内网络环境下载 Hugging Face 模型量化包
- 管理模型预设并在不同机器间迁移

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: 给 Basalt 推理引擎配的 Windows 本地控制面板：启动器 + 引擎 + Python 运行时，一个文件夹拷走就能用，
> L27: 5. 回模型页点「启动模型」。服务起来后 `http://127.0.0.1:<端口>/` 是聊天页，OpenAI 兼容接口在 `/v1/chat/completions`，
> L53: |02 显卡|点选/排序显卡（第一张是主卡）；`--gpu-mode`：peer / split / tensor / pool，份额 `--gpu-share`|

## 星数曲线

```mermaid
xychart-beta
    title "yby1025/dyys-basalt-launcher 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-22", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 8
    line [4, 5, 6, 7, 6, 6]
```

2026-12-13 4 → 2027-01-02 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a4b93b9a9d14` · [字段定义](../../DATASET.md)*
