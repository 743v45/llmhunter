# Kimi（月之暗面 Moonshot）— 原始数据

- 来源：Kimi 开放平台官方文档 platform.kimi.com（agent 检索）
- 检索日期：2026-06-14
- 说明：以下为官方文档事实摘录，带来源链接。可靠度标注沿用 agent 结论

## 重要：模型迭代（官方事实）

- 旧 `kimi-k2` 系列（K2 Thinking / K2 Talk 等）**已于 2026-05-25 下线**
- 当前主力：**kimi-k2.7-code / kimi-k2.6 / kimi-k2.5**
- `kimi-latest` 2026-01-28 下线；`kimi-thinking-preview` 2025-11-11 下线
- 来源：[models.md](https://platform.kimi.com/docs/models.md)

## 计费模式：按 token 付费（无月费订阅套餐）

Kimi 开放平台**不提供按月订阅套餐**，而是**按 token 用量计费**，按账户累计充值金额划分限速等级。

### 模型推理定价（每 1M tokens，¥）

| 模型 | 输入（缓存命中） | 输入（缓存未命中） | 输出 | 上下文 |
|------|------------------|--------------------|------|--------|
| kimi-k2.7-code | 1.30 | 6.50 | 27.00 | 262,144 |
| kimi-k2.6 | 1.10 | 6.50 | 27.00 | 262,144 |
| kimi-k2.5 | 0.70 | 4.00 | 21.00 | 262,144 |
| moonshot-v1-8k | — | 2.00 | 10.00 | 8,192 |
| moonshot-v1-32k | — | 5.00 | 20.00 | 32,768 |
| moonshot-v1-128k | — | 10.00 | 30.00 | 131,072 |

- 1 Token ≈ 1.5-2 个汉字
- 批量推理（Batch API）= 标准价 × 60%
- 来源：[pricing/chat.md](https://platform.kimi.com/docs/pricing/chat.md) 及各模型定价页

### 限速等级（按累计充值）

| 等级 | 累计充值 | 并发 | RPM | TPM | TPD |
|------|----------|------|-----|-----|-----|
| Tier0 | ¥0 | 1 | 3 | 500,000 | 1,500,000 |
| Tier1 | ¥50 | 50 | 200 | 2,000,000 | Unlimited |
| Tier2 | ¥100 | 100 | 500 | 3,000,000 | Unlimited |
| Tier3 | ¥500 | 200 | 5,000 | 3,000,000 | Unlimited |
| Tier4 | ¥5,000 | 400 | 5,000 | 4,000,000 | Unlimited |
| Tier5 | ¥20,000 | 1,000 | 10,000 | 5,000,000 | Unlimited |

- 限速在用户级别，所有模型共享
- 来源：[limits.md](https://platform.kimi.com/docs/pricing/limits.md)

### 限时促销

- 2026-06-12 至 2026-07-02，单笔充值满 ¥500 起 20-30% 阶梯赠券

## C 端订阅（kimi.com）价格：未找到

- 仅查到 "Kimi Business 企业会员"，报价联系 sales@kimi.com
- 个人消费端套餐（连续包月 / 专业 / 旗舰）¥/月 价格：**未找到**（kimi.com/membership 为 SPA，需登录态）
- 来源：[faq.md](https://platform.kimi.com/docs/pricing/faq.md)

## 模型参数与定位

| 模型 | 定位 | 上下文 | 思考模式 | 多模态输入 |
|------|------|--------|----------|-----------|
| kimi-k2.7-code | 最强 Coding 模型（MoE），长程代码任务 | 256K | 仅思考模式（不可关） | 文本 + 图片 + 视频 |
| kimi-k2.6 | 最新通用模型，Agent/代码/视觉全面提升 | 256K | 默认开，可关 | 文本 + 图片 + 视频 |
| kimi-k2.5 | 开源 SoTA，Agent/代码/视觉 | 256K | 默认开，可关 | 文本 + 图片（不支持视频） |
| moonshot-v1-* | 经典文本模型 | 8K/32K/128K | 无 | 仅文本 |
| moonshot-v1-*-vision | 经典视觉模型 | 同上 | 无 | 文本 + 图片 |

- 参数量：官方未公开具体数值；llms.txt 称 K2.5 为"万亿参数"；K2.7-code 明确 MoE 架构
- 来源：[models.md](https://platform.kimi.com/docs/models.md)

## 多模态支持

| 能力 | 支持 | 模型 / 备注 |
|------|------|-------------|
| 图像输入 | ✓ | k2.7-code/k2.6/k2.5/vision（png/jpeg/webp/gif，仅 base64，≤4K）|
| 视频输入 | ✓ | **仅 k2.6 / k2.7-code**（mp4/mov/avi/webm 等，≤2K）|
| 音频输入 | ✗ 未找到 | — |
| 图像生成 | ✗ 未找到 | API 无 |
| 语音/视频生成 | ✗ 未找到 | API 无 |

- 来源：[vision 指南](https://platform.kimi.com/docs/guide/use-kimi-vision-model.md)

## 编程工具 / Agent 支持

官方兼容并出具配置指南：

- ✅ Claude Code（Anthropic 兼容端点 `api.moonshot.cn/anthropic`）
- ✅ Cline、✅ RooCode（VS Code 扩展）
- ✅ Kimi CLI（Moonshot 自研开源终端 Agent）
- ✅ Kimi Agent SDK
- ✅ OpenClaw（跨平台 Agent）

Claude Code 接入（官方推荐配置）：

```bash
export ANTHROPIC_BASE_URL=https://api.moonshot.cn/anthropic
export ANTHROPIC_AUTH_TOKEN=$MOONSHOT_API_KEY
export ANTHROPIC_MODEL=kimi-k2.7-code
export CLAUDE_CODE_SUBAGENT_MODEL=kimi-k2.7-code
export CLAUDE_CODE_AUTO_COMPACT_WINDOW=262144
```

- 并发受 Tier 限速约束（Tier0=1 … Tier5=1000）
- 来源：[agent-support.md](https://platform.kimi.com/docs/guide/agent-support.md)

## 长上下文

- k2.7-code / k2.6 / k2.5：**256K（262,144）**
- moonshot-v1-128k：128K
- 2M 上下文：消费端（App/Web）历史特性，**API 侧无 2M**

## 联网搜索 / 工具 / MCP

- 联网搜索 `$web_search`：**¥0.03/次**（`finish_reason=stop` 不收费）；与思考模式不兼容（k2.7-code 不能用，需 k2.6/k2.5 关思考）
- 12 个官方工具（Formula）：web-search/convert/rethink/memory/excel/fetch/quickjs/code_runner 等，限时免费
- MCP：Kimi Playground 支持，与 ModelScope（魔搭）合作一键同步
- 联网搜索 / MCP 次数硬上限：**未找到**
- 来源：[tools.md](https://platform.kimi.com/docs/pricing/tools.md)、[web-search 指南](https://platform.kimi.com/docs/guide/use-web-search.md)

## 未找到（明确缺口，勿编造）

- C 端个人订阅 ¥/月 价格
- 音频输入
- 图像/语音/视频生成（API 侧）
- 联网搜索/MCP 每日次数上限
- K2.6/K2.7-code 具体参数量
