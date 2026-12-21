<p align="center"><img src="assets/banner.svg" alt="Opinião do Consumidor" width="100%"></p>

# Opinião do Consumidor

**Lo que el cliente dice de una marca, medido con un método abierto.**
**Herramientas y estudios open source de sentimiento del consumidor, con los límites declarados.**

<p align="center"><a href="README.md">English</a> · <a href="README.pt.md">Português</a> · <strong>Español</strong></p>

## Proyectos

| Proyecto | Qué es | Estado |
| --- | --- | --- |
| [opiniao-do-consumidor](https://github.com/opinaodoconsumidor/opiniao-do-consumidor) | Análisis de sentimiento de comentarios de consumidores sobre marcas. Léxico y reglas en portugués, inglés y español, temas, alertas por umbral, informe en Markdown y HTML. | 0.1.0, MIT, pruebas incluidas |

## Cómo trabajamos

- Estudio y herramienta salen juntos. Una afirmación en un documento apunta a código que funciona o a una medición con denominador.
- El dato de ejemplo es sintético y está etiquetado como sintético. Ningún usuario, estrella o cita inventada.
- El límite del método queda en la página. Ironía, mezcla de objetivo y sesgo de léxico están documentados, no escondidos.
- Portugués primero donde el público es brasileño, con versión en inglés y español de las páginas principales.

## Úsalo ahora

```bash
git clone https://github.com/opinaodoconsumidor/opiniao-do-consumidor.git
cd opiniao-do-consumidor
python3 opiniao.py examples/comentarios-sinteticos.csv --saida relatorio.md
```

Salida real del ejemplo sintético, 21/12/2026: 116 comentarios, 48 positivos, 24 neutros, 44 negativos, con alertas en los temas cobro y plazo. El estudio detrás de la herramienta está en el repositorio, en portugués e inglés.

## Licencia

Los proyectos de aquí usan licencia MIT, salvo que un repositorio diga otra cosa.

---

Creado por [Camillo Dantas](https://github.com/camillodantas), especialista en SEO para IA y CEO de Success Makers. [camillodantas.com](https://camillodantas.com)
