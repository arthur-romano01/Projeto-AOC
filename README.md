<h1 align="center"> 🚀 AOCalipse 🚀 <br>
  <img src="https://img.shields.io/badge/UNIFESP-Universidade%20Federal%20de%20S%C3%A3o%20Paulo-215a36" alt="UNIFESP">
  <img src="https://img.shields.io/badge/Arquitetura%20e%20Organiza%C3%A7%C3%A3o%20de%20Computadores-2026.2-215a36" alt="AOC 2026.2">
</h1>

## 📖 Descrição do Produto
<img src="assets/capa.png" align="center" width="100%">

Inspirado na proposta de "Duelo de robôs por turnos" do enunciado do CRIATHON MIPS, AOCalipse é um jogo tático em Assembly MIPS para dois jogadores locais ou um jogador contra o computador. Cada competidor usa um chassi com atributos próprios e começa com 40 pontos de energia. A energia funciona como bateria e vida. Se estiver acima de 40 após o custo ou a recarga da rodada, ativa a Sobrecarga, que duplica o dano causado e o dano sofrido. Vence quem deixar o adversário sem energia. Se os dois terminarem a rodada com zero ou menos, dá empate.

---

## 👥 Integrantes

| Nome                          |   RA   | Email Institucional        |
| :---------------------------- | :----: | :------------------------- |
| Arthur Romano da Luz          | 168498 | arthur.romano01@unifesp.br |
| João Victor Assaoka Ribeiro   | 168863 | joao.assaoka@unifesp.br    |
| Felipe Gabriel de Santana     | 163713 | felipe.santana@unifesp.br  |
| Paulo Felipe Crot Ramos       | 169055 | paulo.crot14@unifesp.br    |
| Luís Felipe Salgado Mitidieri | 158555 | mitidieri.luis@unifesp.br  |

---

## 🛠️ Instruções de Execução

É necessário ter Java e o MARS 4.5. O arquivo principal é `src/main.asm`. [Download oficial do MARS 4.5](https://github.com/dpetersanderson/MARS/releases/tag/v.4.5.1)

### Pela interface do MARS

1. Abra `src/main.asm` em **File → Open**.
2. Em **Settings**, mantenha **Permit extended (pseudo) instructions and formats** ativado e **Delayed branching** desativado.
3. Escolha **Run → Assemble** e depois **Run → Go**.
4. Digite uma opção em algarismos por linha na aba **Run I/O**.

### Pelo terminal

Na raiz do repositório, execute o comando abaixo e ajuste o caminho do `.jar` conforme sua instalação.

```bash
java -jar "$HOME/Downloads/Mars4_5.jar" nc sm src/main.asm
```

Para uma partida rápida, digite `1`, `1`, `3`, `1`, `2`, `0`, um número por linha. O modo local começa com Equilibrado e Tanque, o escudo do Tanque bloqueia o ataque na primeira rodada e o Jogador 1 desiste na rodada seguinte. Mais sequências estão em [Testes reproduzíveis](docs/testes.md).

---

## 🎮 Comandos de Interação

### 1. Modo de jogo

- `1` — Dois jogadores no mesmo computador.
- `2` — Um jogador contra o computador. Use uma semente inteira positiva, como `42`, para repetir os sorteios, ou `-1` para usar o relógio do sistema. A CPU sorteia o próprio chassi e uma ação por rodada.

### 2. Seleção de chassi

Cada jogador humano escolhe seu chassi digitando um número de `1` a `4`.

| Opção | Chassi              | Custo Ataque | Dano Ataque | Custo Defesa | Recarga |
| :---: | :------------------ | :----------: | :---------: | :----------: | :-----: |
|  `1`  | **Equilibrado**     |      4       |      8      |      2       |   10    |
|  `2`  | **Canhoneiro**      |      6       |     14      |      4       |    8    |
|  `3`  | **Tanque**          |      3       |      5      |      1       |   10    |
|  `4`  | **Reator Instável** |      5       |      9      |      3       |   16    |

### 3. Rodadas de ação

A cada turno, o jogador ativo digita a sua ação secreta.

- `1` — **Atacar.** Consome o custo de ataque e aplica dano ao oponente se ele estiver sem escudo.
- `2` — **Defender.** Consome o custo de defesa e bloqueia todo o dano de ataque recebido na rodada.
- `3` — **Recarregar.** Recupera a quantidade de energia definida pelo chassi.
- `0` — **Desistir.** Encerra a partida no menu de ações e dá a vitória ao adversário.

Se você digitar texto, deixar a linha vazia ou escolher um valor inválido, o menu pede outra entrada.

### 4. Sobrecarga

Depois de aplicar os custos ou recargas da rodada, o robô com **mais de 40 pontos** de energia entra em Sobrecarga. O `sll` dobra o dano que ele causa, e um multiplicador dobra o dano que ele sofre. Se os dois estiverem em Sobrecarga, um ataque sem bloqueio causa quatro vezes o dano base.

---

## ⚠️ Limitações Conhecidas

- No modo local, o terminal imprime linhas em branco para ocultar a última jogada. Ainda é possível recuperá-la rolando o histórico para cima.
- O programa coleta as duas ações em sequência e aplica seus efeitos na mesma rodada.
- A CPU sorteia as ações disponíveis com a mesma probabilidade.

---

## 📹 Link do Vídeo de Demonstração
- 🔗 **Vídeo no YouTube/Drive:** `[Link a ser adicionado após a gravação]`

---

## 📁 Estrutura do Repositório
```plaintext
Projeto-AOC/
├── README.md               # Apresentação geral, guia de execução e informações
├── assets/
│   └── capa.png            # Imagem de apresentação
├── src/
│   ├── main.asm            # Implementação principal para o MARS
│   └── main.c              # Implementação de referência em C
└── docs/
    ├── ficha-tecnica.md    # Estruturas de dados, procedimentos e mapeamento de requisitos
    ├── proposta-ideia.md   # Proposta e escopo do trabalho
    ├── testes.md           # Casos de teste reproduzíveis
    └── uso-ia.md           # Registro de ferramentas, finalidades e verificações
```
