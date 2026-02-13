# Pinterest Amazon Affiliate Automation

> Status: Product requirements and implementation plan.

This project is being designed to automate affiliate content discovery and publishing for the **Amazon India marketplace (amazon.in)**.

## What You Want the System to Do

The system should:
- Fetch product details from the **Indian Amazon market**.
- Identify **best-selling products**.
- Track and report the **lowest price in recent history** ("low cost of its history").
- Detect **limited-time offers**.
- Combine these signals and publish them to **Telegram**.
- Always include your **Amazon affiliate link** so the flow helps generate income.

## Planned End-to-End Workflow

1. **Market Data Collection (Amazon.in)**
   - Pull product metadata (title, image, category, rating, review count).
   - Pull current offer/price details (MRP, deal price, discount percentage).
   - Pull best-seller signals (Best Seller Rank / category ranking where available).

2. **Offer Intelligence**
   - Price history storage per ASIN.
   - Lowest-known price computation for each tracked period (7d / 30d / all-time tracked).
   - Limited-time offer detection (deal window, coupon expiry, stock urgency text when present).

3. **Ranking Logic**
   - Score products by a weighted formula, for example:
     - Best-seller strength.
     - Discount depth.
     - Distance from historical low.
     - Offer urgency.
   - Filter low-quality items (low rating, too few reviews, duplicate listings).

4. **Affiliate Link Generation**
   - Convert product URLs to your affiliate-tagged links.
   - Validate link format before publishing.

5. **Telegram Publishing**
   - Compose clean, short posts including:
     - Product title.
     - Current price + discount.
     - Historical low comparison.
     - Deal urgency (if limited-time).
     - Affiliate link.
   - Post automatically to a Telegram channel/group via bot API.

## Suggested Tech Modules

- `collector/` - Amazon India product + pricing ingestion.
- `history/` - price time-series storage and low-price calculations.
- `scoring/` - ranking and filtering logic.
- `affiliate/` - affiliate link builder + validation.
- `publisher/telegram/` - message templating + Telegram bot delivery.
- `scheduler/` - periodic job orchestration.

## Data Points to Store

For each product (ASIN):
- Product identity: ASIN, title, category, URL, image.
- Market quality: rating, review count, rank.
- Pricing: current price, MRP, discount %, currency, timestamp.
- Offer metadata: deal type, start/end, coupon details.
- Derived analytics: historical low, delta from low, score.

## Telegram Message Example

```text
🔥 Amazon India Deal Alert

Product: Noise Smartwatch XYZ
Now: ₹1,999 (was ₹3,999, 50% off)
Lowest tracked: ₹1,899 (Now +₹100)
Offer: Limited-time deal ending soon

Buy here 👉 https://amazon.in/dp/B0XXXXXXX?tag=YOURAFFILIATETAG
```

## Compliance and Risk Notes

- Follow Amazon Associates policy for the Indian program.
- Avoid misleading claims; publish only verifiable price/offer data.
- Include affiliate disclosure where required by platform and local rules.
- Respect Pinterest, Telegram, and Amazon platform terms.

## Next Build Steps

1. Add configuration (`.env`) for Amazon data source, affiliate tag, and Telegram bot credentials.
2. Implement data ingestion for a small category pilot (e.g., Electronics).
3. Add price-history persistence and lowest-price computation.
4. Build Telegram post formatter and scheduled publisher.
5. Add monitoring/logging and basic failure retry logic.
