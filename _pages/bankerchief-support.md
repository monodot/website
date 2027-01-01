---
title: Bankerchief support
layout: page
permalink: /projects/bankerchief/support/
description: Help with the Bankerchief iPhone app, including adding your bank, importing statements, and how to get in touch.
---

## Get in touch

Email [monodot@gmail.com](mailto:monodot@gmail.com).

Please don't send your bank statements. If a file won't import, a description of its columns, or a few made-up lines in the same layout, is enough.

## How do I add my bank?

1. Download a statement from your bank as a CSV or JSON file, and save it in a folder in the Files app.
2. In Bankerchief, tap **Add Account** and choose that folder.
3. Choose your bank under **Format**. If it isn't listed, tap **New Format** and choose which columns hold the date, payee and amount. A preview shows how the statement reads before you save.

## How do I add new statements?

Save them in the same folder, then pull down on Summary or Transactions. Statements that overlap are fine: a transaction that appears in both is counted once.

## Why won't my statement import?

- PDF and Excel files can't be read. Look for a CSV option on your bank's website.
- If the file has account details above the column names, edit the format and set **Skip Lines at Top**.
- A line of totals at the bottom can stop a file importing. Remove it from a copy of the file.

## Why are my card payments counted as spending?

Give the payment the category **Transfer**, on both the bank account and the card. Transfers are left out of income and spending.

## Where are my categories, tags and notes?

They're in `Category Rules.csv`, under Bankerchief in the Files app, unless you chose a file of your own in Settings. Deleting the app deletes its folder, so keep a copy elsewhere if you need one.

## Does Bankerchief connect to my bank?

No. It only reads the files you choose, and sends nothing over the internet. See the [privacy policy](/projects/bankerchief/privacy/).
