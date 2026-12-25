# 2026-12-25 03:21:13 EST — Overnight ignition check (MARKET CLOSED / NO LIVE RANKING)

## Session validation
Friday, December 25, 2026 is Christmas Day. Nasdaq lists U.S. equity markets closed all day; NYSE Arca states it does not run the overnight session commencing the evening before this holiday. Therefore there is no valid U.S. premarket or overnight trading session to rank at this check. This is a calendar-confirmed market closure, not a zero-volume market observation.
Sources:
- Nasdaq 2026 holiday schedule: https://www.nasdaq.com/market-activity/stock-market-holiday-schedule?display=b2b
- NYSE hours and overnight-session holiday exception: https://www.nyse.com/trade/hours-calendars?ecid=PSGONSGCGAENT3

## Connected Webull status
Attempted Webull US_STOCK gainers/losers rankings for PRE_MARKET and AFTER_MARKET. Both connector calls returned: "User input required but current turn is running in a non-interactive mode." No Webull ranking, snapshot, quote, depth, or tick data was obtained. This is an authorization/interactive-input block, not evidence of no movers.
- Webull top five: UNKNOWN / unavailable
- Webull last, % change, volume: UNKNOWN
- bid/ask and quote freshness: UNKNOWN
- tick speed, volume acceleration, buyer control, support: UNKNOWN
No trade approval.

## Public scanner anomaly — quarantined, not a valid market list
A page labeled Dec 25 and updated 00:06 ET displayed:
SGLY $3.68 +96.8%, 33.4M volume, 560K float, 302x RVOL, 1.1% displayed spread;
XIFR $10.76 +95.3%, 27.8M, 81.4M float, 13.8x RVOL, 1.2% spread;
CLRB $1.11 +90.2%, 146M, 8.2M float, 212x RVOL, 0.9% spread;
REBN $1.16 +67.9%, 582K, 6.1M float, 7.1x RVOL, 9.0% spread;
TEAD $0.18 +63.0%, 353M, 26.9M float, 343.1x RVOL, 0.4% spread.
Source: https://alphadashpro.com/premarket-gainers (page claims updated 00:06:33 ET Dec 25).
These values are quarantined as stale/unverified scanner output because U.S. markets are closed and the overnight session is not operating. They are NOT today's movers, not a verified overnight or premarket snapshot, and must not be used to infer ignition, volume, spread, or executable liquidity. Displayed spread is not independently verified bid/ask.
Another premarket page displayed partial rows with missing symbols/prices and "Market closed": https://nexusscreener.pro/premarket-gainers . It is not suitable for candidate ranking.

## Prior-record comparison
Retrieved and preserved the original Dec 24 early snapshot:
https://github.com/Jpuck412/ticker-vault/blob/main/research/daily-watch/2026-12-24_031812_EST_overnight_ignition_partial.md
Prior cohort from that record: TAOP, TEAD, FBLG, CLRB, RGP; exceptions EHGO, HTCR, HIHO, GPRO, MIRA.
No follow-up prices or volume changes can be calculated for Dec 25 because the market is closed. Same-ticker follow-up: NOT AVAILABLE. Newly meaningful live runners: NONE VERIFIABLE.
No false ignition, disappearance, continuation, or support-break conclusion can be assigned today.

Retrieved the public repository metadata for https://github.com/Jpuck412/puck-elite-price-action-v2 . Its stated evidence-first purpose aligns with this quarantine. The repository was not modified.

## Research verdict
- Valid overnight/pre-market top five: NONE — market closed.
- Exceptional new catalyst candidates: NONE verified for a live trading response.
- Fresh original PR/SEC catalyst-to-price-response timing: NOT ASSESSABLE for a closed session; do not infer price response.
- SEC dilution review: no candidate cohort selected because no valid session ranking exists.
- Tape, spread, volume, speed, buyers, support, defined risk: UNKNOWN.
- No trade approved.
- Data quality: HOLIDAY SESSION GATE should suppress all mover ranking and alert generation on this date. Scanner pages showing movers during closure must be quarantined pending next valid session and fresh quote timestamps.
- Deduplication: new unique path/date/time; no earlier file overwritten.

## Sources
- Nasdaq holiday calendar: https://www.nasdaq.com/market-activity/stock-market-holiday-schedule?display=b2b
- NYSE/NYSE Arca holiday and overnight-session schedule: https://www.nyse.com/trade/hours-calendars?ecid=PSGONSGCGAENT3
- Public scanner anomaly (quarantined): https://alphadashpro.com/premarket-gainers
- Partial scanner with market-closed label: https://nexusscreener.pro/premarket-gainers
