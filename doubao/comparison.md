# 豆包（字节跳动）— 对比与换算

- 数据来源：[raw.md](raw.md)（agent 检索官方文档 + 第三方分析，2026-06-14）
- 最后更新：2026-06-14

## 1. 基本信息

- 厂商：字节跳动（火山引擎）
- 主力模型：**Doubao-1.5-pro**（MoE 架构，优于 GPT-4o/3.5 Sonnet）、**Doubao-Seed-2.0-Code**（编程）、**Doubao-Seed-TTS 2.0**（语音合成）、Seedance 2.0 四模态输入、多镜头视频生成
- 订阅产品：
  - **火山方舟 Coding Plan**：Lite ¥8.91/月起（限时 9.9），Pro 额度为 Claude Max 数倍，共享 10+ 编程工具（Claude Code/Cursor/OpenClaw 等）
  - **C 端会员**：标准 ¥68/月、加强 ¥200/月、专业 ¥500/月（2026-05 上线）
- API：按 Token 计价

## 2. 原始额度结构

### C 端订阅（豆包 APP）

| 套餐 | 价格（¥/月） | 上线日期 |
|------|-------------|----------|
| 标准版 | 68 | 2026-05-04 |
| 加强版 | 200 | 同上 |
| 专业版 | 500 | 同上 |

来源：第三方付费订阅分析，可靠度：中（第三方来源，日期未明确）

### 开发者订阅：火山方舟 Coding Plan

| 套餐 | 价格（¥/月起） | 特点 |
|------|---------------|------|
| Lite | 8.91（限时 9.9） | 额度在 10+ 工具中共享 |
| Pro | ?（未明确价格）| 额度为 Claude Max 数倍 |

来源：[volcengine.com/activity/codingplan](https://www.volcengine.com/activity/codingplan)，可靠度：高。

### API 按 Token 定价

| 模型 | 输入（元/百万 tokens）| 输出（元/百万 tokens）|
|------|---------------------------|---------------------------|
| Doubao-Seed-2.0-pro | 3.2 | 16 |
| Doubao-Seed-2.0-lite | 0.6 | 3.6 |

历史数据：Doubao-1.5-pro 处理 100 万 tokens 仅需 0.8 元。

来源：[volcengine.com/docs/82379/1544106](https://www.volcengine.com/docs/82379/1544106)，可靠度：高（官方文档）。⚠️ 价格可能不是最新（2025 年初数据）。

## 3. 归一化月度上限

### ⚠️ 该维度对豆包需分两部分

**C 端会员**：不按 token 计费，无法归一化为"亿 token/月"。提供无限使用（限速未知）。

**火山方舟 Coding Plan**：Lite ¥8.91/月起，Pro 价格未找到。额度"为 Claude Max 数倍" —— 倍数未明确。

**API**：无月度额度，按量付费。

### API 成本换算参考（与订阅制横向对比用）

> 基于 Doubao-Seed-2.0-pro 定价：输入 3.2 元/百万 tokens（¥3.2/M）、输出 16 元/百万 tokens（¥16/M）。假设编程场景输入:输出 = 4:1，加权均价 = (4×3.2 + 1×16)÷5 = **¥5.76/M tokens**。

| 目标月度用量 | 豆包 API 估算月成本 | 对比订阅制 |
|--------------|---------------------|-----------|
| 6 亿 token | ~¥34,560 | MiniMax Plus ¥49 |
| 18 亿 token | ~¥103,680 | MiniMax Max ¥119 |
| 71 亿 token | ~¥409,000 | MiniMax Ultra ¥469 |

> `[推断·低可靠度 — 基于历史 API 定价（2025 年初），且 4:1 输入输出比为假设；C 端会员无法换算；Coding Plan 倍数未明确]`

**结论**：按历史 API 定价粗略换算，达到 MiniMax Plus 月度量级成本高 ~700 倍。但火山方舟 Coding Plan 是订阅制（Lite ¥8.91/月），可能是更具性价比的选择（需了解其实际额度）。官方未明确 Lite/Pro 的具体月度 token 量或与 Claude Max 的倍数。

## 4. 多模态能力矩阵

| 能力 | 支持 | 备注 |
|------|------|------|
| 图像输入 | ✓ | |
| 视频输入 | ✓ | |
| 音频输入 | ✓ | |
| 文本生成 | ✓ | |
| 图像生成 | ✓ | Seedream 5.0 Lite |
| 语音/音频生成 | ✓ | Doubao-Seed-TTS 2.0、同声传译 |
| 视频生成 | ✓ | 多镜头长叙事（5-10 秒），原声音画同步 |

> Seedance 2.0 四模态输入 + 多镜头视频生成（Wide/Medium/Close-up 自动分镜）。可靠度：✅ 官方发布明确。

## 5. 编程工具 / Agent

| 客户端 | 支持 |
|--------|------|
| Claude Code | ✓（火山方舟 Coding Plan 明确列出） |
| Cursor | ✓ |
| OpenClaw | ✓ |
| 其他（10+ 主流编程工具） | ✓ |

- **协议支持**：✅ OpenAI 兼容 API 端点、✅ MCP 协议、✅ A2A 协议（Agent-to-Agent）
- **来源**：[volcengine.com/activity/codingplan](https://www.volcengine.com/activity/codingplan)，可靠度：✅

## 6. 长上下文

| 模型 | 最大上下文 | 输入限制 | 输出限制 |
|------|-----------|----------|----------|
| 豆包 1.8 / Seed-1.6（旗舰） | **256K** | 224K | 32K |
| 基础版 / 免费版 | **128K** | - | - |

> 行业标准：128K 已成主流，部分企业已支持 1M。来源：行业报告。可靠度：⚠️ 2024-2025 数据，2026 年可能已升级。

## 7. 工具 / MCP

| 项目 | 支持 |
|------|------|
| Function Calling | ✓（官方文档支持） |
| 联网搜索插件 | ✓（获取实时公开网络信息）|
| 多格式文件解析 | ✓（知识库对接） |
| MCP 协议 | ✓（与 Claude Code 等工具集成）|
| OpenAI 兼容 API | ✓（标准接入方式）|

> ✅ 工具调用支持确认，但**代码执行环境未明确**（如 Python 执行沙盒）。来源：[volcengine.com/docs/82379/1262342](https://www.volcengine.com/docs/82379/1262342)（Function Calling）+ [volcengine.com/docs/82379/1756990](https://www.volcengine.com/docs/82379/1756990)（联网搜索）。可靠度：✅。缺口：❗ 代码执行未明确。