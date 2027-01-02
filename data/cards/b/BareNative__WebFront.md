# BareNative/WebFront

⭐ 59 · C++ · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/BareNative/WebFront) · [官网](www.webfront.fr) · 组织维护 · 中文 README

**C++ 应用的原生窗口 GUI 库：用 TypeScript/React 写界面，无 Node.js**

Header-only 的 C++23 GUI 框架：应用引擎保留 GPU 设备与线程，在原生窗口内用 Vulkan 或 Metal 绘制场景，界面以 TypeScript/React 编写，由系统自带 web 引擎（WebView2/WKWebView/WebKitGTK）呈现，帧不经桥传输。通过 MCP 向编码 agent 开放创建、预览、类型检查、测试与嵌入的完整工作流，也支持纯终端开发。CI 覆盖 Windows/macOS/Linux/Android/iOS 模拟器；macOS 上页面只能置于场景旁而非覆盖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Header-only C++23，无 Node.js/npm 依赖，界面资源嵌入单一可执行文件
- 原生 GPU 呈现：帧不编码、不复制到 JavaScript、不经桥发送
- 通过 MCP 支持编码 agent 创建、预览、类型检查、测试并嵌入界面
- 二进制 WebSocket 桥直接传输类型化数据，无需 JSON/base64 转换

## 适用场景

- 给现有 C++/CUDA/Vulkan 软件添加现代 UI
- 让编码 agent 按自然语言描述生成并预览界面
- 为嵌入式与无头设备以浏览器形式部署同一界面

## 场景标签

 · 领域:开发者工具/GUI 框架

## 证据(README 行号)

> L5: Not a tool for making websites: a window for your C++ application. Your engine draws in it at its own pace, with Vul
> L76: ## Describe the interface, your agent builds it
> L105: - **Give existing C++ software a UI.** Keep your event loop, worker threads, device control and SIMD or CUDA workl

## 星数曲线

```mermaid
xychart-beta
    title "BareNative/WebFront 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 49 --> 60
    line [50, 53, 54, 55, 56, 57, 59, 59]
```

2026-12-04 50 → 2027-01-02 59（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `dae6229a1aba` · [字段定义](../../DATASET.md)*
