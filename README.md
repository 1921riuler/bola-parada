# Bola parada

Escanteios, faltas, segundas bolas e laterais longos da Série A (2020-2026): quanto dos gols vem daí, quais times criam e sofrem mais e se ser bom nisso se repete.

Página: https://1921riuler.github.io/bola-parada/

- **Método:** [base-futebol-br/analises/bola_parada](https://github.com/1921riuler/base-futebol-br/tree/main/analises/bola_parada).
- **Dados:** Sofascore. Só agregados e medidas derivadas são publicados.

## Como atualizar

1. Colete os chutes com `fut_data/coleta/sofascore_shotmap.js`.
2. Rode `python analises/bola_parada/analise.py ../bola-parada/dados.json` na base.
3. Faça o commit do `dados.json`.
