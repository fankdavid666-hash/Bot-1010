# Deriv 4H Engulfing Bot — Version 2

This version is a diagnostic dashboard designed to make sure Streamlit renders correctly before adding the trading engine.

## Files

- app.py
- requirements.txt
- README.md

## GitHub

Replace the old files in your repository with these three files.

Then in Streamlit Cloud:

1. Open the app.
2. Use **Manage app**.
3. Reboot the app.
4. If necessary, clear the app cache and reboot again.
5. The page should show `Dashboard loaded successfully.`

## What to test

Press **Test Deriv connection**.

If the dashboard loads but the connection test fails, the problem is only with the market-data connection and not Streamlit rendering.

## Important

No API token is required for this diagnostic connection test and no live trades are placed.

After this page is confirmed working, the next version can add:
- 4H candle collection
- engulfing detection
- persistent tick stream
- 50% first-touch detection
- demo execution
- contract monitoring
- trade journal
- risk lock
- live execution only after testing
