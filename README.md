🪶 Audit Quest (Streamlit)

pip install -r requirements.txt
streamlit run app.py

## Estrutura

| Arquivo | O que tem |
|---|---|
| `app.py` | Interface (telas, tabuleiro, minigames) |
| `engine.py` | Regras do jogo, sem dependência de Streamlit |
| `game_data.py` | Tabuleiro, firmas, perguntas, eventos e cenários |
| `tests/test_engine.py` | Valida os dados e simula partidas completas |
