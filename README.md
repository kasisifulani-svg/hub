# Ledger — Trading journal

A lightweight, responsive trade journal for tracking realized net P&L, performance over time, and trading discipline.

## Run it

Open `index.html` in a modern browser. No build step or external dependencies are needed.

## Features

- Log and edit long/short trades with size, entry, exit, fees, strategy, notes, and plan adherence.
- Automatically calculates realized net P&L (price movement × position size, less fees).
- View all-time net P&L, win rate, profit factor, and trade count.
- Review a cumulative equity curve with 7-day, 30-day, 90-day, and all-time ranges.
- Set four daily process commitments and track the check-in score.
- Search the journal, delete individual trades, clear the journal, and export a CSV.
- Keeps entries in browser `localStorage`; data is not uploaded to a server.

## Notes

The P&L calculation assumes the entered position size is in units and prices are denominated in USD. Adjust entries for your instrument's contract multiplier or currency conversion when needed. This is a journaling utility, not financial advice. Clearing browser storage will remove saved entries.
