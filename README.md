# Crypto Signal Alert (n8n Workflow)

An automated **n8n** workflow that fetches hourly OHLCV market data for **BTC/USD**, **SOL/USD**, **ETH/USD**, and **XRP/USD**, analyzes each pair using **Groq (`llama-3.3-70b-versatile`)**, and sends an HTML email alert whenever a `BUY` or `SELL` signal is detected.

## How It Works

```text
Schedule Trigger
   ├── BTC/USD (Twelve Data API) ─► Code (format OHLCV) ─┐
   ├── SOL/USD (Twelve Data API) ─► Code (format OHLCV) ─┼─► Merge ─► AI Agent (Groq) ─► Edit Fields ─► If (BUY/SELL) ─► Send an Email
   ├── ETH/USD (Twelve Data API) ─► Code (format OHLCV) ─┤                                                   └─► No Operation (HOLD)
   └── XRP/USD (Twelve Data API) ─► Code (format OHLCV) ─┘
```

### AI Output Format
For each crypto pair, the AI Agent returns a JSON object with:
- `pair` (e.g. `BTC/USD`)
- `signal` (`BUY` / `SELL` / `HOLD`)
- `confidence` (`0–100`)
- `entry_zone`
- `stop_loss`
- `take_profit`
- `reasoning`

## Setup Instructions

1. **Import the workflow into n8n**
   - Open your n8n instance and create a new workflow.
   - Click the `...` menu (top right) → **Import from File**.
   - Select [`workflow.json`](workflow.json).

2. **Add your Twelve Data API key**
   - Get a free API key from [Twelve Data](https://twelvedata.com/).
   - Open each of the 4 HTTP Request nodes (`BTC/USD`, `SOL/USD`, `ETH/USD`, `XRP/USD`) and replace `YOUR_TWELVEDATA_API_KEY` with your actual key.

3. **Configure Groq credentials**
   - Open the **Groq Chat Model** node.
   - Create or select your **Groq API** credential (`llama-3.3-70b-versatile`).

4. **Configure SMTP email alerts**
   - Open the **Send an Email** node.
   - Replace `your-email@example.com` in **From Email** and **To Email**.
   - Connect your **SMTP** credentials.

5. **Set your schedule & activate**
   - Configure the desired interval in **Schedule Trigger** and toggle the workflow **Active**.

## Disclaimer

This workflow is for **educational and informational purposes only**. It is not financial advice—always do your own research before trading.
