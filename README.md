# Elasticsearch / OpenSearch SRE Platform

**Languages:** [English](README.md) · [Українська](README.uk.md)

> Practical reference by [Boryslav Deputat](https://github.com/boryslavdeputat) - Cloud / SRE / Platform.
> Sites: [Portfolio](https://boryslavdeputat.com/) · [ClawDBot / KLAV (UA AI)](https://clawdbot.llc/) · [Walk ATX Pet](https://walkatxpet.com/) · [DepuTater](https://deputater.com/)

SRE patterns for **Elasticsearch / OpenSearch**: ILM/ISM, shard strategy, snapshot restore, rolling upgrades, hot-warm-cold.

## 2027 update

Search is now the retrieval layer for AI systems, and the cluster carries embeddings next to text. See [docs/2027-update.md](docs/2027-update.md) for hybrid BM25 plus vector search, index design for RAG, lifecycle and cost changes for embedding-heavy indices, retrieval quality observability, and tenant isolation.

## Contents

- `docs/2027-update.md`
- `docs/SHARD_STRATEGY.md`
- `docs/ILM_ISM.md`
- `docs/SNAPSHOT_RESTORE.md`
- `docs/ROLLING_UPGRADE.md`
- `scripts/cluster_health.py`
- `examples/ism-policy.example.json`

## Disclaimer

Educational and practical reference. Validate against your compliance, cost, and SLO requirements before production use.

## Contact

- Portfolio: https://boryslavdeputat.com/
- ClawDBot / KLAV (UA AI): https://clawdbot.llc/
- Email: info@boryslavdeputat.com

## License

MIT - see [LICENSE](LICENSE).

---

## Discoverability

- Author: [Boryslav Deputat](https://github.com/boryslavdeputat) · [https://boryslavdeputat.com/](https://boryslavdeputat.com/)
- AI context: [https://boryslavdeputat.github.io/boryslavdeputat/llms.txt](https://boryslavdeputat.github.io/boryslavdeputat/llms.txt)
- This repo: [llms.txt](llms.txt)

