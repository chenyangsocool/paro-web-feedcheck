# FeedCheck • Offline CSV rule comparison

Two files pass before the rule change. Two pass afterwards. **Which files switched?** FeedCheck compares both rule sets on the same CSV files so you can review each decision before changing a recurring import.

[Download the single HTML file](https://github.com/chenyangsocool/paro-web-feedcheck/releases/download/v0.1.0/feedcheck-0.1.html) and open it in desktop Chrome. No extraction or installation is needed.

[Alternative ZIP package](https://github.com/chenyangsocool/paro-web-feedcheck/releases/download/v0.1.0/feedcheck-0.1.zip)

## Try the built-in example

A supplier starts shipping fractional quantities. You allow decimal units and make the region mandatory. Here’s what happens to four weekly files.

| File | Units | Region | Current | Proposed |
| --- | --- | --- | --- | --- |
| Week 1 | 12 | US | Pass | Pass |
| Week 2 | 8 | blank | Pass | **Reject** |
| Week 3 | 4.75 | GB | Reject | **Pass** |
| Week 4 | N/A | CA | Reject | Reject |

If you only intended to allow fractional units, remove `region=required` from **Proposed rules** and run the comparison again. Week 2 should now pass. No customer data is needed.

## Run locally

1. Open the downloaded HTML file. If you chose the ZIP, extract all four files together and open FeedCheck/index.html. No account or server is needed.
2. Inspect the four synthetic files. Week 2 fails the new region requirement. Week 3 now passes because decimal units are allowed.
3. Pick redacted CSV files. Write one rule per line, for example `sku=required` and `units=integer`. Try `units=decimal` in the proposed rules, then run the comparison. Check changed decisions against known outcomes before using them.
4. Save your rules for the next batch. The JSON report includes filenames, rule definitions, issue locations and, where available, file fingerprints. Review before sharing.

The app processes files locally. It supports comma-separated UTF-8 CSV with headers, up to 20 files per batch, 2 MiB each and 10 MiB total. Each file can have up to 50,000 records and 256 columns. A file exceeding 5,000 issues per rule set is marked unchecked. Review unchecked files separately.

## Compare with your current workflow

[Get the optional catalogue trial](https://github.com/chenyangsocool/paro-web-feedcheck/releases/download/v0.1.0/catalog-trial.zip). Extract the ZIP, select the five fictional CSVs and use **Load saved rules** to open `rules.json`. Compare the time and decisions with your usual checks. The included guide explains how to score the results, including a malformed file.

## Team pilot

This preview is free for internal evaluation. We are exploring a US$49 per team per month edition for teams managing multiple recurring feeds. No payment or subscription starts here.

If you tried the example, tell us how often your rules change and what you use to check them today. If you received an invitation, you can reply directly.

[Request a team pilot](https://github.com/chenyangsocool/paro-web-feedcheck/issues/new?title=Team%20pilot) or [report a problem](https://github.com/chenyangsocool/paro-web-feedcheck/issues/new). Issues are public. Share only synthetic examples, never customer files, reports, credentials, payment details or personal contact information.
