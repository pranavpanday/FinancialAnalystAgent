# Stock Agent

An n8n chat agent that analyses a stock from a plain-language request such as "tell me about Tesla". It combines an AI reading of a weekly price chart with recent news and sentiment, then replies with a structured report.

> **Disclaimer:** This project is for education and research only. Its output is AI-generated, may be wrong, and is not financial advice.

## How It Works

The project has two n8n workflows. The agent handles the conversation and calls the stock tool when it needs chart analysis.

```mermaid
flowchart LR
    U[Chat message] --> A[AI Agent]
    M[OpenRouter model] -.-> A
    B[Simple Memory] -.-> A
    A <--> T[Tavily search]
    A <--> S[Stock tool sub-workflow]
    S --> C[Chart-Img: weekly chart, volume and MACD]
    C --> D[Download chart image]
    D --> V[Vision model: MACD analysis]
    V --> R[Analysis text and chart URL]
```

| File | Workflow | Purpose |
| --- | --- | --- |
| `Stock_Agent.json` | Stock Agent | Chat trigger, AI agent, conversation memory and Tavily search |
| `Stock_Tool_Demo.json` | Stock Tool Demo | Takes a ticker, generates a TradingView-style chart and analyses it with a vision model |

## Report Sections

The agent is prompted to return:

1. **Overall Summary:** a 2–3 sentence overview
2. **Quantitative Snapshot:** key financial metrics (see [Limitations](#limitations))
3. **Detailed Technical Analysis:** MACD, signal line, histogram, divergences and overall posture
4. **News And Sentiment:** positive drivers, risks and analyst views
5. **Integrated Outlook:** where the technicals and sentiment agree or conflict, with catalysts and risks

## Prerequisites

- An [n8n](https://n8n.io) instance, cloud or self-hosted
- An [OpenRouter](https://openrouter.ai) API key
- A [Tavily](https://tavily.com) API key
- A [Chart-Img](https://chart-img.com) API key

## Setup

### 1. Import The Workflows

In n8n, import `Stock_Tool_Demo.json` first, then `Stock_Agent.json`.

### 2. Add Your API Keys

| Service | Workflow | Node | Where |
| --- | --- | --- | --- |
| OpenRouter | Both | OpenRouter Chat Model | Create and select an OpenRouter credential |
| Tavily | Stock Agent | Tavily Tool | `Authorization` header: `Bearer YOUR_TAVILY_API_KEY` |
| Chart-Img | Stock Tool Demo | HTTP Request | `x-api-key` header: `YOUR_CHART_IMG_API_KEY` |

For Tavily and Chart-Img, an n8n Header Auth credential is safer than typing the key into the node, because keys typed into a node are included when the workflow is exported.

### 3. Choose The Models

Select a model in each OpenRouter Chat Model node:

- **Stock Agent:** a model that supports tool calling
- **Stock Tool Demo:** a model that supports image input

### 4. Connect The Stock Tool To The Agent

The exported `Call My Sub-workflow` node is not connected to the agent, and its workflow ID belongs to the original n8n instance. Replace it:

1. Delete `Call My Sub-workflow` from the Stock Agent workflow.
2. On the AI Agent node, add a **Call n8n Workflow Tool** under **Tools**.
3. Name it `Stock Tool` and select your imported Stock Tool Demo workflow.
4. Use a description such as: `Generates and analyses a weekly stock chart. Input must be only the ticker symbol, for example TSLA.`

The sub-workflow reads the ticker from a field called `query`.

### 5. Fix The Chart URL

In Stock Tool Demo, open `Edit Fields1` and set the `response` value to:

```text
{{ $json.text }}

Chart: {{ $('HTTP Request').item.json.url }}
```

The exported version reads the URL from `HTTP Request1`, which downloads the image and does not output the URL.

## Usage

1. Test Stock Tool Demo by itself. It includes pinned sample input for `TSLA`.
2. Open Stock Agent and start a chat.
3. Ask about a NASDAQ-listed company:

```text
Tell me about Apple
What is the technical outlook for NVDA?
Analyse Tesla and compare the chart with recent news
```

## Customization

These settings are in the JSON body of the `HTTP Request` node in Stock Tool Demo:

| Setting | Current Value | Notes |
| --- | --- | --- |
| `symbol` | `NASDAQ:<ticker>` | Change the prefix for another exchange, such as `NYSE:` |
| `interval` | `1W` | Chart timeframe |
| `studies` | Volume, MACD | Indicators drawn on the chart |
| `theme` | `dark` | Chart theme |

If you change the indicators, update the prompt in `Basic LLM Chain` to match. The report format is set in the AI Agent's system message.

## Limitations

- **NASDAQ only:** the exchange prefix is hard-coded, so tickers listed elsewhere may fail.
- **No financial data source:** the agent's prompt asks for key financial metrics, but the stock tool returns only chart analysis. Check any figures in the report, or add a market data API.
- **Chart reading is approximate:** the vision model interprets an image, not the underlying price data.

## Troubleshooting

| Problem | Likely Cause |
| --- | --- |
| The agent never analyses a chart | The stock tool is not connected to the agent (step 4) |
| The chart request fails | Invalid Chart-Img key, a non-NASDAQ ticker, or extra text sent with the ticker |
| The chart analysis is generic or fails | The selected model does not support image input |
| The chart link is missing | The URL expression has not been updated (step 5) |

## Security

Never commit real API keys. Before exporting or pushing a workflow, check the JSON for `Authorization` and `x-api-key` values and replace them with placeholders.
