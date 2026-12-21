<p align="center"><img src="assets/banner.svg" alt="Opinião do Consumidor" width="100%"></p>

# Opinião do Consumidor

**What customers say about a brand, measured with an open method.**
**Open source tools and studies for consumer sentiment, with the limits stated.**

<p align="center"><strong>English</strong> · <a href="README.pt.md">Português</a> · <a href="README.es.md">Español</a></p>

## Projects

| Project | What it is | State |
| --- | --- | --- |
| [opiniao-do-consumidor](https://github.com/opinaodoconsumidor/opiniao-do-consumidor) | Sentiment analysis of consumer comments about brands. Lexicon and rules in three languages (Portuguese, English, Spanish). Themes, threshold alerts, reports in Markdown or HTML. | 0.1.0, MIT, tests included |

## How we work

- Study and tool ship together. A claim in a document points to code that runs or to a measurement with its denominator.
- Example data is synthetic and labeled synthetic. No invented user, star or citation.
- Method limits stay on the page. Irony is documented. Target mixing too. Lexicon bias, same treatment. Nothing hidden.
- Portuguese first where the audience is Brazilian. Main pages also exist in English. Spanish versions follow the same rule.

## Use it now

```bash
git clone https://github.com/opinaodoconsumidor/opiniao-do-consumidor.git
cd opiniao-do-consumidor
python3 opiniao.py examples/comentarios-sinteticos.csv --saida relatorio.md
```

Real output from the synthetic example, 2026-12-21: 116 comments, 48 positive, 24 neutral, 44 negative, with alerts on billing and deadline themes. The study behind the tool sits in the repository. Portuguese and English versions are there.

## License

Projects here use the MIT license unless a repository says otherwise.

---

Created by [Camillo Dantas](https://github.com/camillodantas), SEO for AI specialist and CEO of Success Makers. [camillodantas.com](https://camillodantas.com)
