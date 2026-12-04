# Case studies

Four LLM systems I designed, built and run. In each one the model proposes and code decides: the model reads, extracts or drafts, deterministic code checks the result and owns every action that matters, and a person signs off where judgment is needed.

| Case study | What it is | Status |
|---|---|---|
| [AI Trader](ai-trader/README.md) | Claude researches and proposes equity trades. Deterministic Python checks a written mandate and places every order; the model never holds a broker tool. | Live on my own account |
| [News Radar](news-radar/README.md) | About 185 sources, one ranked page and a daily digest. The model cites story IDs; every link, date and source name comes from the database. | Daily personal use |
| [Smart Receipt Agent](receipt-agent/README.md) | A vision model reads receipts; a YAML rules engine, not the model, decides the tax treatment; a person supplies what the receipt cannot. | Working prototype |
| [Customer-Service Agent](cs-agent/README.md) | A client's customer inbox on an instant-messaging channel. Answers come only from a reviewed knowledge base; anything that needs judgment goes to staff. | Live for a client |

Source code for all four is private: they handle real money, client conversations and personal records. These write-ups explain the architecture and the decisions. I'm happy to walk through the code in an interview.

Portfolio: [dian-mitux.github.io](https://dian-mitux.github.io) · Contact: dian.phd.ai@gmail.com
