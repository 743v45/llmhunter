# 豆包（字节跳动）— 原始数据

- 来源：agent 搜索 doubao.com / volcengine.com 官方文档 + 第三方分析文章
- 检索日期：2026-06-14
- 说明：C 端订阅/Coding Plan 来自官方或可信第三方（标注日期）；API 定价来自官方文档。可靠度沿用 agent 结论。

## 计费/套餐（原始）

### C 端订阅（豆包 APP）

- **标准版**：¥68/月
- **加强版**：¥200/月
- **专业版**：¥500/月
- **上线日期**：2026 年 5 月 4 日

来源：第三方付费订阅分析文章 [openaxo.com/innovation/doubao-ai-paid-subscription-analysis](https://openaxo.com/innovation/doubao-ai-paid-subscription-analysis)，2026-06 检索。可靠度：中（第三方来源，日期未明确）

### 开发者订阅：火山方舟 Coding Plan

- **Lite 套餐**：¥8.91/月起（限时 9.9 元）
- **Pro 套餐**：用量为 Claude Max 数倍
- **特点**：额度在 Claude Code、Cursor、OpenClaw 等 10+ 主流编程工具中共享

来源：[www.volcengine.com/activity/codingplan](https://www.volcengine.com/activity/codingplan)（火山方舟 Coding Plan 页）。可靠度：高。

### API 按 Token 定价

| 模型 | 输入价格（元/百万 tokens）| 输出价格（元/百万 tokens）| 来源 |
|------|---------------------------|---------------------------|------|
| Doubao-Seed-2.0-pro | 3.2 | 16 | [volcengine.com/docs/82379/1544106](https://www.volcengine.com/docs/82379/1544106) |
| Doubao-Seed-2.0-lite | 0.6 | 3.6 | 同上 |
| Doubao-1.5-pro（历史）| 处理 100 万 tokens 仅需 0.8 元 | - | 同上 |

来源：[volcengine.com/docs/82379/1544106](https://www.volcengine.com/docs/82379/1544106)。可靠度：高。

## 主力模型（原始）

### Doubao-1.5-pro

- **架构**：稀疏 MoE（混合专家模型）
- **效率**：激活参数为稠密模型的 1/7，实现 7 倍性能杠杆
- **性能**：综合得分优于 GPT-4o、Claude 3.5 Sonnet（2025 年 1 月评测）

### 新系列（2026）

- **Doubao-Seed-2.0-Code**：编程模型
- **Doubao-Seed-TTS 2.0**：语音合成，支持情感表现和声音复刻
- **豆包大模型 2.0**：即将发布
- **Doubao-Seed-ICL 2.0**：声音复刻

来源：综合官方发布与第三方分析。可靠度：✅ 官方来源明确。但：未找到具体参数量（强调 MoE 架构而非总参数）。缺口：❗ 参数量未明确。

## 多模态支持（原始）

### 输入支持（Seedance 2.0）

- **四模态输入**：文本、图像、音频、视频
- **限额**：同时上传 9 张图片、3 个视频、3 个音频片段

### 生成能力

- **视频生成**：多镜头长叙事（Wide / Medium / Close-up 自动分镜）
- **时长**：5 秒或 10 秒视频
- **音频**：原声音画同步，生成原生音轨
- **图像**：多图融合创作

### 其他生成模型

- **Seedream 5.0 Lite**：视觉推理生图
- **豆包音乐模型**：图片成曲、灵感成曲
- **同声传译模型**

来源：官方发布信息 + 第三方分析。可靠度：✅ 官方发布明确。

## 编程工具 / Agent（原始）

### 支持工具

- ✅ **Claude Code**
- ✅ **Cursor**
- ✅ **OpenClaw**
- ✅ **10+ 主流编程工具**

### 接入方式

- **OpenAI 兼容 API 端点**（主流标准）
- **MCP 协议**支持（Model Context Protocol）
- **A2A 协议**（Agent-to-Agent）

来源：[www.volcengine.com/activity/codingplan](https://www.volcengine.com/activity/codingplan)（火山方舟 Coding Plan 页）。可靠度：✅ Coding Plan 官方页面明确列出。

## 长上下文（原始）

### 豆包 1.8 / Seed-1.6（旗舰版）

- **最大上下文**：256K tokens（约 26 万字）
- **输入限制**：224K tokens
- **输出限制**：32K tokens

### 基础版 / 免费版

- **最大上下文**：128K tokens

### 2026 趋势

- 中金报告预测：强化学习、模型记忆、上下文工程将取得突破
- 行业标准：128K 已成主流，部分企业已支持 1M tokens

来源：官方发布 + 行业报告。可靠度：⚠️ 数据来自 2024-2025，2026 年可能已升级。

## 工具 / MCP（原始）

### 支持能力

- ✅ **Function Calling**：官方文档支持
- ✅ **联网搜索插件**：获取实时公开网络信息
- ✅ **多格式文件解析**：知识库对接

### 协议支持

- ✅ **MCP 协议**：与 Claude Code 等工具集成
- ✅ **OpenAI 兼容 API**：标准接入方式

来源：[volcengine.com/docs/82379/1262342](https://www.volcengine.com/docs/82379/1262342)（Function Calling）+ [volcengine.com/docs/82379/1756990](https://www.volcengine.com/docs/82379/1756990)（联网搜索插件）。可靠度：✅。

**缺口**：❗ 未明确说明"代码执行沙盒"（如 Python 执行环境）。工具调用支持确认，但具体执行环境未明确。

## 未找到（明确缺口）

- ❗ Doubao-1.5-pro / Doubao-Seed-2.0 系列的参数量（仅强调 MoE 架构）
- ❗ API 定价是否是最新的（部分数据来自 2025 年初）
- ❗ 代码执行环境详情
- ❗ Token 福利包的具体 "Claude Max 数倍" 倍数
- ❗ 月度订阅（C 端）是否有进一步定价细节