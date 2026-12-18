# Oja: Telegram business assistant for market traders (n8n)

Oja is a Telegram bot, built in n8n, that helps small traders run their shop by chat. A trader sends a text or voice note and an n8n Agent records sales, manages stock and reports on the business.

## How it works

```
Telegram message --> Oja Agent - Telegram Entry
                       |- voice note? download + transcribe (OpenAI)
                       |- tag message with chat_id and role (owner / customer)
                       '- Ask Oja Agent (n8n Agent, per-chat session memory)
                             |- Oja Tool - Record Sale
                             |- Oja Tool - Manage Stock
                             |- Oja Tool - Get Inventory
                             |- Oja Tool - Business Report
                             |- Oja Tool - Trader Profile
                             '- Oja Tool - Notify Owner

Every day 07:00 (Africa/Lagos) --> Oja Agent - Daily Summary
   |- load registered traders
   |- Business Report for "yesterday"
   '- send the summary on Telegram
```

## Workflows

| File | Purpose |
|---|---|
| `oja-agent-telegram-entry` | Telegram trigger, voice transcription, calls the agent, sends the reply (with an error fallback) |
| `oja-agent-daily-summary` | Sends each trader yesterday's report at 07:00 Lagos time |
| `oja-tool-record-sale` | Validates a sale, saves the transaction, then reduces stock. Sends a low-stock alert when stock crosses the threshold |
| `oja-tool-manage-stock` | Add product, restock, set stock, set threshold, update prices |
| `oja-tool-get-inventory` | Lists a trader's products, flagging low stock and missing costs |
| `oja-tool-business-report` | Sales, estimated gross profit, top sellers, restocks and low stock for `today`, `yesterday` or `week` |
| `oja-tool-trader-profile` | Register, update or read a trader's profile |
| `oja-tool-notify-owner` | Sends a Telegram message to the owner |

## Data tables

Create these n8n data tables. The IDs in the exported JSON are from the original instance and must be re-selected after import.

- **traders**: `trader_id`, `telegram_chat_id`, `business_name`, `preferred_language`, `registration_date`, `summary_hour`, `is_demo`
- **products**: `trader_id`, `product_id`, `product_name`, `unit`, `current_stock`, `purchase_cost`, `selling_price`, `low_stock_threshold`, `low_stock_alerted`, `is_demo`
- **transactions**: `transaction_id`, `trader_id`, `transaction_type`, `product_id`, `product_name`, `quantity`, `unit_price`, `total_amount`, `cogs`, `gross_profit`, `timestamp`, `is_demo`, `cost_known`, `customer_name`, `customer_chat_id`

## Setup

1. Import each file from `workflows/` into n8n (Workflows, then Import from file). Import the tool workflows first.
2. Create the data tables above, then re-select them in every Data Table node.
3. Add credentials: a Telegram bot token (from @BotFather) and an OpenAI key (voice transcription only).
4. Replace `YOUR_OWNER_TELEGRAM_CHAT_ID` in `oja-agent-telegram-entry` and `oja-tool-notify-owner` with your own chat ID.
5. Create an n8n Agent that can call the six tool workflows, then select it in the "Ask Oja Agent" node. Re-select the tool workflows in each "Execute Workflow" node that references them.
6. Publish `oja-agent-telegram-entry` and `oja-agent-daily-summary`.

## Notes and known limitations

- Credentials and personal IDs are stripped from the exports.
- The daily summary currently ignores each trader's `summary_hour` and sends everyone's report at 07:00.
- Initial stock for a newly created product is not logged as a transaction.
- Stock updates read the row and then write the new total, so two simultaneous sales of one product can race.
