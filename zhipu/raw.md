# 智谱（Zhipu）订阅套餐 — 原始数据

- 来源：用户提供套餐限额文案 + agent 检索 docs.bigmodel.cn 官方文档
- 检索日期：2026-06-14
- 说明：限额部分为用户提供；模型/多模态/工具部分为官方文档摘录（带来源）。可靠度沿用 agent 标注

## 产品定位

智谱面向开发者的核心订阅产品是 **GLM Coding Plan**（编码套餐，面向编程 Agent 用户），分 Lite/Pro/Max 三档。注意与"智谱清言" C 端聊天订阅区分，本数据对应 **GLM Coding Plan**。

来源：[coding-plan/overview](https://docs.bigmodel.cn/cn/coding-plan/overview)

## 套餐限额（原始）

| 套餐 | 每 5 小时限额（动态刷新，额度在请求消耗 5 小时后刷新重置） | 每周限额（自下单时开启，7 天周期刷新） |
|------|------|------|
| Lite | 最多约 80 次 prompts | 最多约 400 次 prompts |
| Pro | 最多约 400 次 prompts | 最多约 2000 次 prompts |
| Max | 最多约 1600 次 prompts | 最多约 8000 次 prompts |

- **1 次 prompt ≈ 触发 15-20 次模型调用**（预估值，随项目复杂度/代码库大小浮动）
- 月度可用额度按 API 定价折算 ≈ **月订阅费的 15-30 倍**（已计入周限额）
- 自动续费；不支持退款；取消续费需提前 3 天
- **限售状态**：自 2026-01-23 10:00 起限售，每日 10:00(UTC+8) 释放新库存；续订/升级不受限

来源：[overview](https://docs.bigmodel.cn/cn/coding-plan/overview)、[faq](https://docs.bigmodel.cn/cn/coding-plan/faq)

## 价格（¥/月）

| 套餐 | 月费（¥/月） | 活动价 | 限时价 | 主要额度特征 |
|------|-------------|--------|--------|--------------|
| **Lite** | **¥49** | ¥44 | ¥34（限时） | ~80 prompts/5h, ~400/周, 100 MCP/月 |
| **Pro** | **¥149** | — | — | ~400 prompts/5h, ~2000/周 |
| **Max** | **¥469** | — | — | ~1600 prompts/5h, ~8000/周, 含 GLM-5 专精版 |

- 包年新套餐享 **7 折**
- 老套餐（无周限额）**2026-04-30** 起停止自动续订，需迁移到新套餐
- 自动续费；不支持退款；取消续费需提前 3 天

> 可靠度：**高**（tvly 搜索 2026-06-14，多源一致）
> 来源：[lightnote 测评](https://blog.lightnote.com.cn/china-ai-coding-plan-benchmark)、[博客园对比](https://www.cnblogs.com/wzxNote/p/19648084)、[gist](https://gist.github.com/szn868/3de39bb13afe95470483fffb214efde3)、[官方迁移说明](https://docs.bigmodel.cn/cn/coding-plan/transition)

## 套餐支持的模型（所有套餐同款，差异在额度）

- **GLM-5.2**（当前旗舰，对标 Claude Opus）
- **GLM-5-Turbo**（增强基座，对标 Claude Opus）
- **GLM-4.7**（高智能，对标 Claude Sonnet）
- **GLM-4.5-Air**（高性价比，默认 Haiku 档）

### 额度消耗系数（关键）

| 模型 | 全天系数 |
|------|----------|
| GLM-4.7 / GLM-4.5-Air | 1 倍 |
| GLM-5.2 / GLM-5-Turbo | 高峰期(14:00-18:00) **3 倍**、非高峰 **2 倍** |

- **限时福利**：GLM-5.2/5-Turbo 非高峰期按 1 倍抵扣，持续到 2026-09 底
- 体验卡仅支持 GLM-4.7 + GLM-4.5-Air

来源：[overview](https://docs.bigmodel.cn/cn/coding-plan/overview)、[faq](https://docs.bigmodel.cn/cn/coding-plan/faq)

## 多模态支持（GLM 全系，原始）

**输入理解：**

| 能力 | 支持的模型 |
|------|-----------|
| 图像输入 | GLM-5V-Turbo、GLM-4.6V、GLM-OCR、GLM-4.1V-Thinking、GLM-4V-Flash |
| 视频输入 | GLM-5V-Turbo、GLM-4.6V（MP4/MOV/M4V，本地≤8M）、GLM-Realtime |
| 音频输入 | GLM-ASR-2512、GLM-4-Voice、GLM-Realtime、GLM-TTS-Clone |
| 实时音视频 | GLM-Realtime（跨文本/音频/视频，通话记忆 2 分钟） |

**生成能力：**

| 能力 | 模型 |
|------|------|
| 图像生成 | **GLM-Image**（旗舰，文字渲染 SOTA）、CogView-4、CogView-3-Flash（免费） |
| 视频生成 | **CogVideoX-3**（旗舰，首尾帧）、Vidu Q1/Q2、CogVideoX-Flash（免费，4K/60fps） |
| 语音合成 | GLM-TTS、GLM-TTS-Clone（3 秒克隆音色） |

> 命名注：当前为 **CogView-4**（图）+ **CogVideoX-3**（视频），"CogViewX" 单一品牌名已不用。

来源：[model-overview](https://docs.bigmodel.cn/cn/guide/start/model-overview)

## 编程工具 / Agent（原始）

**兼容客户端（完整清单）：**

- Coding Agent（优先保障）：Claude Code、Claude for IDE、OpenCode、ZCode、TRAE、CodeBuddy、Lingma、Qoder、Kilo、MonkeyCode、**Cline**、Droid、**Roo Code**、Crush、Goose、**Cursor**
- 通用 Agent（次级）：OpenClaw、Cherry Studio、Hermes Agent

**编程端点（两套协议）：**

- Anthropic Messages（Claude Code）：`https://open.bigmodel.cn/api/anthropic`
- OpenAI Chat Completions（Cline/Roo/Cursor）：`https://open.bigmodel.cn/api/coding/paas/v4`
- ⚠️ base URL 去掉 `coding` 会走标准 API 计费，不享套餐额度

**并发（推荐项目数，无绝对数字）：**

| 套餐 | 推荐同时项目数 |
|------|----------------|
| Lite | 单个 |
| Pro | 1-2 |
| Max | 2+ |

- 并发动态调整（Max > Pro > Lite），低峰期更高；项目内可用 Subagent 并发

来源：[tool/others](https://docs.bigmodel.cn/cn/coding-plan/tool/others)、[usage-notes](https://docs.bigmodel.cn/cn/coding-plan/usage-notes)

## 长上下文（原始）

| 模型 | 上下文 | 最大输出 |
|------|--------|----------|
| GLM-5.1/5/5-Turbo/4.7/4.7-FlashX/4.6 | 200K | 128K |
| GLM-4.5-Air/AirX | 128K | 96K |
| GLM-4-Long | **1M** | 4K |
| **GLM-5.2** | 200K（`glm-5.2[1m]` 后缀开 **1M**） | 128K |

- Claude Code 用 1M 需设 `CLAUDE_CODE_AUTO_COMPACT_WINDOW=1000000`

来源：[model-overview](https://docs.bigmodel.cn/cn/guide/start/model-overview)、[latest-model](https://docs.bigmodel.cn/cn/coding-plan/latest-model.md)

## MCP / 工具次数（原始）

套餐内置 4 个 MCP：

| MCP 工具 | Lite | Pro | Max |
|----------|------|-----|-----|
| 联网搜索 + 网页读取 + 开源仓库（**三者共享月度合计**） | 100 次/月 | 1000 次/月 | 4000 次/月 |
| 视觉理解 MCP（基于 GLM-4.6V） | 不计月度，与模型共享 5h prompt 池 | | |

- 达月度上限后当月不可再用；4 个 MCP 仅套餐内可用

来源：[overview](https://docs.bigmodel.cn/cn/coding-plan/overview)、[faq](https://docs.bigmodel.cn/cn/coding-plan/faq)

## 用户实测基准

- 80 次 prompts ≈ 30M+ token，按 33M 算（用户实测）

## 未找到（明确缺口）

- [x] ~~Lite/Pro/Max 具体月费（¥/月）~~ → 已确认：Lite ¥49 / Pro ¥149 / Max ¥469（见上"价格"章节）
- [x] ~~是否含年付优惠~~ → 已确认：包年新套餐享 7 折
- [ ] 套餐内是否含图像/视频生成额度（CogView/CogVideoX 是否计入套餐，还是独立 API 计费）
