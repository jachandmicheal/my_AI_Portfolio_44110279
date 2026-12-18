# Mini-Project: Used Car Price Insight Assistant

**Problem:** Buyers often don't know if a used car's asking price is fair.

**Live app:** https://used-car-price-assistant-cafurhkbjzqh76ejhqfgb3.streamlit.app/
**Full repository:** https://github.com/jachandmicheal/used-car-price-assistant

## How it works
1. Load a CSV of cars (152 synthetic rows).
2. Pick a car. Pandas finds comparables: same brand and model, within ±2 years and ±20,000 km.
3. Pandas calculates the median price and gives a Fair, High, or Low verdict using a ±10% rule. Fewer than 3 comparables shows "Not enough data."
4. Groq (model `openai/gpt-oss-20b`) explains the verdict, gives a checklist, and lists three negotiation points, using only the rows it's sent.

## Testing
- 11 tests in `test-log.md`: 10 required plus one extra.
- 10 passed, 1 failed (the AI explanation), and the failure is recorded.

## Improvement
I changed one prompt rule to stop the AI from inventing facts. It removed the "sold" and "1–3 years old" claims, but it still gave a wrong price range. The result is recorded honestly in `test-log.md`.

## Responsible AI
- The verdict is calculated by pandas, not the AI.
- Every page says this is an estimate, not a valuation.
- The data does not show condition, and the app doesn't claim it.
- The API key is kept in Streamlit Secrets, not in the code.
