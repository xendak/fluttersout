**Autor:**

- Izasabela Oliveira da Paz Chaves
- Pedro Guimãraes Alves Freitas
- Rafael Georgetti Grossi

**Disciplina:** Laboratório de Desenvolvimento para Dispositivos Móveis

**Instituição:** PUC Minas

---

# Lights Out (Multi-State)

Este projeto é uma evolução do clássico puzzle **Lights Out**, desenvolvido em
**Flutter** integrado à engine de jogos **Flame**. Diferente da versão original
que possui apenas dois estados (ligado/desligado), este jogo permite customizar
a complexidade com múltiplos estados e diferentes tamanhos de tabuleiro.

## 🎮 Como Jogar

### Objetivo

O objetivo do jogo é manipular o tabuleiro até que **todas as peças fiquem com a
mesma cor** (a cor alvo de vitória, indicada pelo quadrado "WIN" no topo da
tela).

### Mecânica Básica

- **Toque (Tap):** Ao tocar em uma célula, o estado (cor) dela e o de suas
  vizinhas diretas (em formato de cruz: cima, baixo, esquerda, direita) avançará
  para o próximo estado.
- **Ciclo de Cores:** Se uma célula estiver na última cor da paleta e for
  ativada, ela retornará para a primeira cor do ciclo.
- **Toque Longo (Long Press):** Abre um menu de contexto rápido que permite
  forçar uma célula específica a assumir uma cor exata.

### Configuração Inicial (Setup)

Antes de começar uma partida, o jogador pode ajustar a dificuldade:

- **Tamanho do Tabuleiro (Board Size):** Grades de 3x3 até 9x9.
- **Número de Estados (Number of States):** De 2 (clássico) até 7 cores
  simultâneas.

---

## 🛠️ Funcionalidades em Destaque

- **Geração de Solução (Anti-Lock):** O jogo nunca gera um tabuleiro impossível.
  A classe lógica cria um tabuleiro resolvido e o "embaralha" reversivelmente.
  Através do botão **"SOLUTION"**, o jogador pode ver uma grade que indica
  exatamente quantas vezes cada peça precisa ser tocada para resolver o puzzle a
  partir do estado atual.
- **Motor Gráfico (Flame):** Renderização focada em performance fora da árvore
  de Widgets tradicional do Flutter, utilizando `FlameGame` e
  `RectangleComponent`.
- **Suporte a Temas:** Alternância fluida entre Modo Claro (Light) e Modo Escuro
  (Dark), ajustando todo o esquema de cores da interface e do fundo da tela de
  jogo.
- **Rastreamento:** Acompanhamento em tempo real de movimentos gastos (Moves) e
  tempo de partida.

---

## ⚙️ Como Funciona (Arquitetura Técnica)

A separação de responsabilidades foi fundamental no desenvolvimento do jogo,
dividindo o projeto em três camadas principais:

1. **Camada de Lógica (`GameLogic`)** Gerencia puramente as regras matemáticas,
   independentemente da interface. Ela calcula as transições de estado, gerencia
   a matriz de soluções em tempo real (compensando os toques do jogador) e
   verifica as condições de vitória.
2. **Camada da Engine Flame (`Lightsout` e `CellComponent`)** Responsável pelo
   loop do jogo e pela renderização visual de alta performance.

- A classe `Lightsout` gerencia a responsividade e o layout, garantindo que o
  tabuleiro se adapte a qualquer tamanho de tela (`_layoutBoard`).
- A classe `CellComponent` utiliza mixins do Flame (como `TapCallbacks`) para
  interceptar toques brutos na tela (canvas) e traduzi-los em coordenadas
  matemáticas que interagem com a `GameLogic`.

3. **Camada de UI Flutter (`SetupScreen` e `GameScreen`)** A interface que
   envolve o jogo. Utiliza o `GameWidget` para hospedar o canvas do Flame,
   enquanto os botões, menus e o pop-up de vitória são construídos com os
   tradicionais e eficientes Widgets do Flutter.

---

## Preview

![Game](./assets/game.png)
*Exemplo de uma partida em andamento no modo escuro com um tabuleiro 4x4.*


---

## Build

### Pré-requisitos
Certifique-se de ter o [Flutter SDK](https://flutter.dev/docs/get-started/install) instalado e configurado na sua máquina.

### Passos para rodar localmente

Instale as dependências do Flutter e do Flame:

```bash
flutter pub get
```

Execute o projeto no seu emulador, navegador ou dispositivo conectado:
```bash
flutter run
```

Gerando o Executável (Build)

Para gerar o arquivo de instalação (APK) para Android:
```bash
flutter build apk
```

Para compilar para desktop (Linux), caso tenha as dependências nativas configuradas:
```bash
flutter build linux
```
