# Gemini 4 Live 教程：0.39 秒开口的实时语音模型，怎么用才不白花钱


## 这是什么

Google 在 2026 年 12 月 2 日发布了两个新的实时音频模型，是 Gemini 3.8 Live / 3.5 Live Translate 的下一代：

- **Gemini 4 Live（`gemini-4-live`）**：实时语音对话模型，听你说话、边想边开口回答，一个模型完成听、想、说
- **Gemini 4 Live Translate（`gemini-4-live-translate`）**：实时语音翻译模型，70 多种语言，边听边翻

两个模型都在同一天开始推送：Gemini App、Google AI Studio、Gemini Live API 里已经能用；Antigravity 的语音模式也已经接上了；Search Live、Google Translate、Google Meet 正在陆续推送；搭载 Gemini 的智能眼镜 12 月 10 日上市。

## 关键数字

- **首音频 0.39 秒**：从你说完到它开口只要 0.39 秒，比上一代 Gemini 3.8 Live 快 3 倍多（上一代要 1 秒以上）
- **思考档位可调**：简单对话用默认档位求快，复杂任务把思考拉满。思考拉满时，语音任务得分 Tau Voice v2 **79.6%**（上一代 65.1%），多步工具调用也不容易掉链子
- **2000 多个预设音色**：在 AI Studio 里可以直接试听挑选；想用自己的声音复刻一个专属音色也可以，但只对 Gemini API 的 Tier 3 项目开放，还要过口头同意验证
- **主动视频（Proactive Video）**：接上摄像头或屏幕画面，画面变了它会自己开口说话，不用你先问。AI Studio 里有个开关就能开，Live API 里是预览版
- **Live Translate 开口不到 2 秒**：上一代要 3 秒多，现在不到 2 秒就能出翻译；回声处理也改进了，外放、戴耳机、面对面聊天都不容易把自己的声音再翻一遍

## 能用来干什么

- **实时语音助手**：客服、电话语音 agent、边说话边查订单/改预约的场景——模型会先应你一声，再在后台并行把活干完，不用你干等
- **实时翻译**：出国问路、跟外国客户开会、看外语导游讲解，70 多种语言实时翻；Google Translate App 里直接就能用，任意耳机都行
- **免手动的视觉助手**：摄像头对着一样东西，画面一变它就主动报出来。官方例子是给视障人士用的 Aira Explorer，正在和真人解说员一起测试
- **Antigravity 里免手写代码**：语音模式下可以直接口述开多文件任务、改 bug，边干活边听进度汇报，口头批准常规步骤；高风险操作还是要点一下鼠标确认
- **Search Live 的语音问答**：边说话边出可视化回答，产品对比、本地结果、分步指南直接显示在屏幕上

## 先说清楚：免费档和付费档不是一回事

Live API 有免费档，但免费档的请求可能被 Google 用来改进产品；付费档按量计费，音频输出是贵的那个：

| 用量 | 免费档 | 付费价（每百万 token） |
| --- | --- | --- |
| 文本输入 | 免费 | $0.75 |
| 音频输入 | 免费 | $3.00（约 $0.005 / 分钟） |
| 图片/视频输入 | 免费 | $1.00（约 $0.002 / 分钟） |
| 文本输出（含思考 token） | 免费 | $4.50 |
| 音频输出 | 免费 | $12.00（约 $0.018 / 分钟） |

Live Translate 更贵：音频输入 $3.50 / 百万 token，音频输出 $21.00 / 百万 token。上面这张表是写稿时从 Google AI Studio 定价页转述的价格，正式用之前先在 AI Studio 里看一眼当天的价——Google 的模型定价会变。

## 前置条件

- **不用写代码的路**：一个 Google 账号，装 Gemini App 或 Google Translate App 就行
- **AI Studio 路**：Google 账号 + 一个 Gemini API Key，在 AI Studio 里申请，免费档就能试
- **Live API 路**：同一个 API Key，按量计费；想复刻自己的声音要 Tier 3 项目
- **Meet 里的实时翻译**：要符合条件的 Google AI 订阅或 Workspace 订阅，不是所有账号都有

## 用法一：不用写代码，直接在 App 里试（最快）

1. 打开 Gemini App，进 Gemini Live，选一个带本地口音的新音色（美国、英国、印度、印尼、韩国、巴西口音都有）
2. 直接开口说话，感受 0.39 秒开口的速度；复杂问题可以让它边想边答
3. 要翻译就打开 Google Translate App，选 Live Translate，70 多种语言，戴任意耳机都能听

## 用法二：在 AI Studio 里调参数（适合想做产品的人）

1. 打开 Google AI Studio，模型选 `gemini-4-live`
2. 思考档位：简单对话留空或选 MINIMAL 求快；要它多步推理、调工具时选 LOW / MEDIUM / HIGH
3. 音色：2000 多个预设音色里试听挑一个，也可以直接在 API 里指定
4. 主动视频：AI Studio 里打开 Proactive Video 开关，接摄像头或屏幕画面，看它会不会在画面变化时主动开口

## 用法三：Gemini Live API 接进自己的应用

Live API 走 WebSocket，模型字符串就是 `gemini-4-live`，翻译用 `gemini-4-live-translate`。关键点：

- 思考档位用 `thinking_level` 字段：不填或 MINIMAL 是默认快模式，LOW / MEDIUM / HIGH 打开后台推理
- 高思考档位下要用 **NON_BLOCKING 的函数声明**，并跟踪 `server_content.interaction_status`；阻塞式函数调用和函数响应的排期在高思考模式下不支持
- 预设音色列表可以用 `GET /v1beta/voices?type=prebuilt` 拉，在 `speech_config` 里指定
- 电话语音、网页应用、直播流这些场景，LiveKit、Agora、Stream 这些实时平台已经接好了，不用自己从头搭

## 风险与提醒

- **音频输出贵**：$12 / 百万 token，按分钟算是 $0.018 / 分钟。长时间对话先拿 MINIMAL 档位 + 免费档试，确认效果再开付费
- **还是预览版**：AI Studio 和 Live API 里的状态是预览，企业版 Gemini for business 还要再等等，接口细节可能变
- **免费档的代价**：免费档请求可能被用来改进产品，敏感内容走付费档
- **复刻声音门槛高**：自定义音色只对 Tier 3 项目开放，要过口头同意验证，别指望刚注册就能用
- **所有音频带 SynthID 水印**：模型生成的语音里有不可察觉的水印，可以被检测出来
- **翻译不是万能**：日常对话、问路、开会够用；合同、医疗这种高风险场合别只靠它

---

# Gemini 4 Live Tutorial: A Real-Time Voice Model That Starts Speaking in 0.39 Seconds — How to Use It Without Wasting Money

> Draft status: written 2026-12-03 from Google's official announcement blog. To be pushed after wang creates the empty repo `Gemini-4-Live-tutorial`.
> Verified: 2026-12-03 00:30 UTC. Sources: Google's official blog (published 2026-12-02) and the Google AI Studio pricing page (prices relayed via secondary reporting — see the pricing section, and check the AI Studio page before spending).
> API usage is checked against the official docs and has not been run locally; the Live API is pay-as-you-go beyond the free tier.

## What it is

Google announced two new real-time audio models on December 2, 2026, the next generation after Gemini 3.8 Live / 3.5 Live Translate:

- **Gemini 4 Live (`gemini-4-live`)**: a real-time voice conversation model — it hears you, reasons, and answers out loud in a single model
- **Gemini 4 Live Translate (`gemini-4-live-translate`)**: live speech translation across 70+ languages, translating as you speak

Both started rolling out the same day: available now in the Gemini app, Google AI Studio, and the Gemini Live API; voice mode in Antigravity is already connected; Search Live, Google Translate, and Google Meet are rolling out; the Gemini-powered smart glasses launch December 10.

## Key numbers

- **0.39 seconds to first audio**: from the moment you finish speaking to the moment it starts talking — over 3x faster than Gemini 3.8 Live (which took over a second)
- **Adjustable thinking levels**: keep the default level for fast simple turns, turn thinking up for hard tasks. At high thinking it scores **79.6%** on Tau Voice v2 (up from 65.1%), so multi-step tool calls complete reliably
- **2,000+ preset voices**: browse and audition them in AI Studio; custom voice replication is available too, but only for Tier 3 projects in the Gemini API, with verbal consent verification
- **Proactive Video**: with a live camera or screen feed, it speaks up when the scene changes without waiting to be asked. A toggle in AI Studio, preview in the Live API
- **Live Translate starts in under 2 seconds**: down from over 3 seconds in the previous generation; echo handling is improved, so it doesn't re-translate its own speaker audio on phones, speakers, or wearables

## What it's for

- **Real-time voice agents**: customer service, phone agents, checking an order or changing a booking mid-conversation — the model acknowledges you immediately and does the work in parallel instead of leaving you in silence
- **Live translation**: asking directions abroad, meetings with foreign clients, following a tour guide in another language, across 70+ languages; works in the Google Translate app with any headphones
- **Hands-free visual assistance**: point a camera at something and it calls out changes as they happen. Google's example is Aira Explorer for blind and low-vision users, now testing alongside human interpreters
- **Hands-free coding in Antigravity**: voice mode lets you kick off multi-file tasks and debug by talking, hear live progress, and verbally approve routine steps; high-impact actions still need a click
- **Search Live voice Q&A**: ask out loud and get glanceable visual answers — product comparisons, local results, step-by-step guides — while the conversation continues

## First, the free tier and the paid tier are not the same thing

The Live API has a free tier, but free-tier requests may be used to improve Google's products. Paid usage is metered, and audio output is the expensive part:

| Usage | Free tier | Paid price (per 1M tokens) |
| --- | --- | --- |
| Text input | Free | $0.75 |
| Audio input | Free | $3.00 (about $0.005 / min) |
| Image/video input | Free | $1.00 (about $0.002 / min) |
| Text output (incl. thinking tokens) | Free | $4.50 |
| Audio output | Free | $12.00 (about $0.018 / min) |

Live Translate costs more: $3.50 / 1M tokens audio input, $21.00 / 1M tokens audio output. These prices are relayed from the Google AI Studio pricing page as of writing — check the AI Studio page before spending, as Google's model pricing changes.

## Prerequisites

- **No-code route**: a Google account and the Gemini app or Google Translate app
- **AI Studio route**: a Google account + a Gemini API key from AI Studio; the free tier is enough to try it
- **Live API route**: the same API key, pay-as-you-go; custom voice replication needs a Tier 3 project
- **Meet speech translation**: requires an eligible Google AI subscription or Workspace subscription — not every account has it

## Method 1: Try it in the app, no code (fastest)

1. Open the Gemini app, go to Gemini Live, and pick one of the new voices with local accents (US, UK, India, Indonesia, South Korea, Brazil)
2. Just start talking and feel the 0.39-second response; let it think aloud on harder questions
3. For translation, open the Google Translate app, pick Live Translate — 70+ languages, any headphones work

## Method 2: Tune parameters in AI Studio (for builders)

1. Open Google AI Studio and select the model `gemini-4-live`
2. Thinking level: leave it unset or pick MINIMAL for fast simple turns; pick LOW / MEDIUM / HIGH when it needs multi-step reasoning and tool use
3. Voice: audition the 2,000+ preset voices and pick one, or specify one directly in the API
4. Proactive Video: flip the toggle in AI Studio, connect a camera or screen feed, and see whether it speaks up when the scene changes

## Method 3: Wire the Gemini Live API into your own app

The Live API runs over WebSocket. The model string is `gemini-4-live`; translation uses `gemini-4-live-translate`. Key points:

- Set the thinking level with `thinking_level`: omit it or use MINIMAL for the fast default mode, LOW / MEDIUM / HIGH for background reasoning
- At high thinking levels, use **NON_BLOCKING function declarations** and track `server_content.interaction_status`; blocking function calls and function-response scheduling are unsupported there
- List preset voices with `GET /v1beta/voices?type=prebuilt` and pass one in `speech_config`
- For telephony, web apps, and live streams, real-time platforms including LiveKit, Agora, and Stream are already integrated — no need to build from scratch

## Risks and reminders

- **Audio output is expensive**: $12 / 1M tokens, about $0.018 / minute. Test on the MINIMAL level and the free tier first, and only switch to paid once the effect is confirmed
- **Still in preview**: preview status in AI Studio and the Live API; enterprise availability in Gemini for business is coming later, and API details may change
- **The free tier has a cost**: free-tier requests may be used to improve Google's products — use the paid tier for sensitive content
- **Voice replication has a high bar**: custom voices are Tier 3 only, with verbal consent verification — don't expect it to work on a fresh account
- **All audio carries a SynthID watermark**: generated speech is detectably watermarked
- **Translation isn't universal**: fine for everyday conversation, directions, and meetings; don't rely on it alone for contracts or medical situations
