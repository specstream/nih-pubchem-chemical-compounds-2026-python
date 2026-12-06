# NIH NLM PubChem Chemical Compounds (125.07M Compounds, 2026) (Python CLI & Loader)

Zero dependency Python loader and CLI for the 5,000 row open sample of **125,069,671 verified records** from SpecStream ([https://specstream.ai/data/chemical](https://specstream.ai/data/chemical)).

## Open dataset mirrors

* **Hugging Face:** [https://huggingface.co/datasets/SpecStreamAI/nih-pubchem-chemical-compounds-2026](https://huggingface.co/datasets/SpecStreamAI/nih-pubchem-chemical-compounds-2026)
* **Kaggle:** [https://www.kaggle.com/datasets/specstream/nih-pubchem-chemical-compounds-2026](https://www.kaggle.com/datasets/specstream/nih-pubchem-chemical-compounds-2026)
* **Full live index (125,069,671 records):** [https://specstream.ai/data/chemical](https://specstream.ai/data/chemical)
* **Free browser lookup tool:** [https://specstream.ai/tools/pubchem-chemical-lookup](https://specstream.ai/tools/pubchem-chemical-lookup)

## Quick start

```bash
python3 cli.py --limit 10
python3 cli.py --query "keyword" --limit 20
```

## Full API, MCP server, and Pro Pass

* **$2 free API credit (no card):** [https://specstream.ai/signup](https://specstream.ai/signup) ($1/1,000 fast search, $0.80/1,000 extract)
* **Monthly Pro Pass ($49/mo):** [https://specstream.ai/v1/billing/credit-plans/checkout?plan=starter](https://specstream.ai/v1/billing/credit-plans/checkout?plan=starter)
* **MCP server:** `npx -y @specstream/mcp-server`

Zero PII: zero personal emails, zero personal phone numbers, zero sole traders.
