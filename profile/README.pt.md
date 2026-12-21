<p align="center"><img src="assets/banner.svg" alt="Opinião do Consumidor" width="100%"></p>

# Opinião do Consumidor

**O que o cliente fala da marca, medido com método aberto.**
**Ferramentas e estudos open source de sentimento do consumidor, com os limites declarados.**

<p align="center"><a href="README.md">English</a> · <strong>Português</strong> · <a href="README.es.md">Español</a></p>

## Projetos

| Projeto | O que é | Estado |
| --- | --- | --- |
| [opiniao-do-consumidor](https://github.com/opinaodoconsumidor/opiniao-do-consumidor) | Análise de sentimento de comentários de consumidores sobre marcas. Léxico e regras em três idiomas (português, inglês, espanhol). Temas, alertas por limiar, relatório em Markdown ou HTML. | 0.1.0, MIT, testes incluídos |

## Como trabalhamos

- Estudo e ferramenta saem juntos. Afirmação em documento aponta para código que roda ou para medição com denominador.
- Dado de exemplo é sintético e rotulado como sintético. Nenhum usuário, estrela ou citação inventada.
- Limite de método fica na página. Ironia, mistura de alvo e viés de léxico estão documentados, não escondidos.
- Português primeiro onde o público é brasileiro, com versão em inglês e espanhol das páginas principais.

## Use agora

```bash
git clone https://github.com/opinaodoconsumidor/opiniao-do-consumidor.git
cd opiniao-do-consumidor
python3 opiniao.py examples/comentarios-sinteticos.csv --saida relatorio.md
```

Saída real do exemplo sintético, 21/12/2026: 116 comentários, 48 positivos, 24 neutros, 44 negativos, com alertas nos temas cobrança e prazo. O estudo por trás da ferramenta está no repositório. Versão em português e versão em inglês, as duas lá.

## Licença

Os projetos daqui usam licença MIT, salvo quando um repositório disser outra coisa.

---

Criado por [Camillo Dantas](https://github.com/camillodantas), especialista em SEO para IA e CEO da Success Makers. [camillodantas.com](https://camillodantas.com)
