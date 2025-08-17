# 🎮 Jogo de Trigonometria

Um jogo educativo onde figuras geométricas caem na tela e o jogador deve identificar o número de lados de cada figura.

## 🎯 Como Jogar

1. **Objetivo**: Identifique o número de lados das figuras que caem na tela
2. **Controles**: Clique nos botões numéricos correspondentes ao número de lados
3. **Pontuação**: 
   - Acerto = +número de lados da figura
   - Figura que cai sem ser clicada = -2 × número de lados
   - **Regra especial**: Quadrados e losangos (4 lados)
     - Acerto = +4 pontos
     - Se cair = -8 pontos

## 🔢 Figuras Disponíveis

- Polígonos de 3 a 12 lados
- Polígonos de 15 e 20 lados
- **Total**: 13 tipos diferentes

## ✨ Características

- **Cores aleatórias** para cada figura (exceto branco)
- **Velocidades variáveis** de queda
- **Sistema anti-repetição**: não surgem duas figuras iguais simultaneamente
- **Efeitos visuais** de explosão ao acertar
- **Interface responsiva** para desktop e mobile

## 🚀 Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/dianacalheiro/jogo-trigonometria.git
   cd jogo-trigonometria
   ```

2. Instale as dependências:
   ```bash
   npm install
   ```

3. Execute o jogo:
   ```bash
   npm start
   ```

4. Abra [http://localhost:3000](http://localhost:3000) no seu navegador

## 🛠️ Tecnologias Utilizadas

- **React** - Interface do usuário
- **Canvas API** - Renderização das figuras geométricas
- **CSS3** - Estilização e animações
- **JavaScript ES6+** - Lógica do jogo

## 📱 Compatibilidade

- ✅ Desktop (Chrome, Firefox, Safari, Edge)
- ✅ Mobile (iOS Safari, Chrome Mobile)
- ✅ Tablet

## 🎓 Valor Educativo

Este jogo ajuda a desenvolver:
- **Reconhecimento de formas geométricas**
- **Contagem e identificação de lados**
- **Reflexos e coordenação**
- **Matemática básica** (soma e subtração)

## 🏗️ Estrutura do Projeto

```
src/
├── App.js          # Componente principal com lógica do jogo
├── App.css         # Estilos do jogo
├── index.js        # Ponto de entrada da aplicação
└── index.css       # Estilos globais
```

## 🎮 Dicas para Jogar

1. **Observe bem** o formato da figura antes de clicar
2. **Seja rápido**, mas preciso - figuras caem em velocidades diferentes
3. **Priorize figuras complexas** (mais lados = mais pontos)
4. **Atenção especial** aos quadrados e losangos (penalidade dobrada)

## 📈 Futuras Melhorias

- [ ] Sistema de níveis de dificuldade
- [ ] Ranking de pontuações
- [ ] Modo multijogador
- [ ] Efeitos sonoros
- [ ] Mais tipos de figuras geométricas
- [ ] Tutorial interativo

---

**Desenvolvido com ❤️ usando React**
