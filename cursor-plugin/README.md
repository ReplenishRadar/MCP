# ReplenishRadar for Cursor and Grok

Ask about your Shopify and Amazon inventory in plain words: what is about to run out, what to reorder, what is on its way, and what a supplier still owes you. The plugin connects to [ReplenishRadar](https://replenishradar.com), which watches your stock and sales and prepares your purchase orders.

## Before you start

You need a ReplenishRadar API key. Keys are on the Standard plan and up. In ReplenishRadar, open **Settings > Apps and AI**, and create one under **API keys**. The key starts with `rr_sk_` and is shown once.

A key reaches one store. A read-only key can look things up and cannot change anything. Choose what a key may do when you create it.

## Install

1. In Cursor, open **Settings > Plugins** and install **ReplenishRadar**.
2. When Cursor asks for **ReplenishRadar API key**, paste your key.
3. Start a new chat and ask: "Which products are most likely to run out?"

Before the plugin is in the Cursor marketplace, copy this folder to `~/.cursor/plugins/local/replenishradar` and reload the window.

## What it connects to

One address, `https://api.replenishradar.com/api/mcp`. Your key goes there in the `Authorization` header and nowhere else. The plugin has no scripts, hooks or background jobs.

The tools are listed at [replenishradar.com/docs/mcp](https://replenishradar.com/docs/mcp). A purchase order made by an assistant starts as a draft, and has to be approved before it can go to a supplier.

## Stop access

Turn off or delete the key in ReplenishRadar under **Settings > Apps and AI**.

## Help

support@replenishradar.com
