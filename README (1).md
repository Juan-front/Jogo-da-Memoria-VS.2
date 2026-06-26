# 🃏 JS Emoji Memory Game — v2

Versão melhorada do **Jogo da Memória com Emojis** — desafio da [DIO](https://dio.me).

## ✨ Novidades da v2

| Feature | Detalhes |
|---|---|
| 🎯 Níveis de dificuldade | Fácil 4×4 (120s) · Médio 5×4 (90s) · Difícil 6×4 (60s) |
| ⏳ Contagem regressiva | Timer decrescente com barra visual (branco → amarelo → vermelho) |
| 🎨 Temas de emoji | Animais · Comidas · Esportes · Países |
| 👥 Modo multiplayer local | 2 jogadores se revezam, quem fizer mais pares vence |
| 🏆 Ranking local | Top 10 melhores tempos salvo no `localStorage` |
| 🔊 Sons (Web Audio API) | Flip, acerto, erro e vitória — sem arquivos externos |
| 💥 Animação de erro | Shake nos cards errados em vez de virar silenciosamente |

## 🕹️ Como jogar

**Solo:** escolha tema e dificuldade → encontre todos os pares antes do tempo acabar.

**Multiplayer:** os jogadores se revezam. Acertou um par? jogue de novo. Errou? passa a vez. Quem tiver mais pares ao final vence.

## 🛠️ Tecnologias

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

Zero dependências externas. Sons gerados via `Web Audio API` pura.

## 📂 Como rodar

```bash
git clone https://github.com/seu-usuario/js-emoji-memory-game.git
cd js-emoji-memory-game
open index.html
```

## 🔗 Links

- 📁 **Repositório original:** [digitalinnovationone/js-emoji-memory-game](https://github.com/digitalinnovationone/js-emoji-memory-game)
- 🎓 **Curso:** [DIO](https://web.dio.me)
