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

## Manual payment verification

Customers pay by bank transfer and the owner verifies each payment by hand:

1. The agent works out the price and calls **Create Order**. This saves the order as `awaiting_proof` and returns the total and the bank details to send to the customer.
2. The customer sends a screenshot or photo of the payment. **Telegram Entry** routes it to **Submit Payment Proof**, which marks the order `pending_owner` and forwards the image to the owner with **Confirm** and **Reject** buttons.
3. The owner taps a button. **Payment Decision** handles it:
   - **Confirm:** runs Record Sale (saves the transaction and reduces stock), marks the order `paid` and tells the customer.
   - **Reject:** puts the order back to `awaiting_proof` and asks the customer to resend proof.
4. Only the owner's chat ID can use the buttons, and an order can only be decided once.

| File | Purpose |
|---|---|
| `oja-tool-create-order` | Validates the order, saves it, returns payment details |
| `oja-flow-submit-payment-proof` | Links a customer's proof image to their open order and sends it to the owner |
| `oja-flow-payment-decision` | Handles the owner's Confirm / Reject button tap |

Set your own bank details (`YOUR_BANK`, `YOUR_ACCOUNT_NUMBER`, `YOUR_ACCOUNT_NAME`) in the "Build Order" node of `oja-tool-create-order`.

## Pricing safeguards

- **Locked customer prices:** Create Order always uses the owner's listed selling price and ignores any price the agent passes in.
- **Price guardrails:** Manage Stock sends the owner a warning when a new price is below cost or the margin is under 5% (`MIN_MARGIN` in the "Check Price Margin" node).
- **Weekly price review:** `oja-agent-weekly-price-review` messages each trader every Monday at 08:00 (Lagos) listing prices not updated for 7+ days, using the `price_updated_at` column.

## Data tables

Create these n8n data tables. The IDs in the exported JSON are from the original instance and must be re-selected after import.

- **traders**: `trader_id`, `telegram_chat_id`, `business_name`, `preferred_language`, `registration_date`, `summary_hour`, `is_demo`
- **products**: `trader_id`, `product_id`, `product_name`, `unit`, `current_stock`, `purchase_cost`, `selling_price`, `low_stock_threshold`, `low_stock_alerted`, `price_updated_at`, `is_demo`
- **orders**: `order_id`, `trader_id`, `customer_chat_id`, `customer_name`, `product_id`, `product_name`, `quantity`, `unit_price`, `total_amount`, `status` (`awaiting_proof`, `pending_owner`, `paid`), `proof_file_id`, `created_at`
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
