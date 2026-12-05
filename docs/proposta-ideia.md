# Proposta de Projeto: AOCalipse (MIPS)

## 1. Identificação do Grupo e Produto
- **Nome Provisório do Produto:** AOCalipse
- **Disciplina:** Arquitetura e Organização de Computadores (AOC) — UNIFESP 2026.2
- **Link do Repositório no GitHub:** [https://github.com/arthur-romano01/Projeto-AOC](https://github.com/arthur-romano01/Projeto-AOC)
- **Integrantes:**

| Nome                          |   RA   | Email Institucional        |
| :---------------------------- | :----: | :------------------------- |
| Arthur Romano da Luz          | 168498 | arthur.romano01@unifesp.br |
| João Victor Assaoka Ribeiro   | 168863 | joao.assaoka@unifesp.br    |
| Felipe Gabriel de Santana     | 163713 | felipe.santana@unifesp.br  |
| Paulo Felipe Crot Ramos       | 169055 | paulo.crot14@unifesp.br    |
| Luís Felipe Salgado Mitidieri | 158555 | mitidieri.luis@unifesp.br  |

---

## 2. Objetivo, Público Previsto e Descrição da Interação Principal
- **Objetivo:** Criar um jogo tático de combate em turnos simultâneos para dois jogadores ou um jogador contra o computador em assembly MIPS, onde cada competidor personaliza seu chassi, gerencia recursos de energia e tenta antecipar as ações do oponente para zerar seus pontos de vida.
- **Público Previsto:** Estudantes de computação, entusiastas de jogos de estratégia em terminal e interessados em arquiteturas RISC.
- **Interação Principal:**
  1. **Seleção de Modo de Jogo:** O usuário escolhe se deseja jogar no modo **PvP** (2 jogadores humanos) ou contra o **Computador (CPU/Bot)**.
  2. **Configuração de Semente Aleatória (Seed RNG):** Exclusivo para o modo contra o computador. O programa solicita ao usuário um número inteiro positivo como semente do gerador de números pseudoaleatórios, permitindo partidas variadas e ao mesmo tempo determinísticas/reproduzíveis (útil para testes). Se o usuário inserir `-1`, o sistema utiliza o tempo atual do sistema (`syscall 30 - time`) como semente dinâmica. No modo 2 jogadores, essa etapa é dispensada.
  3. **Seleção de Chassi:** Na fase preparatória, cada jogador escolhe seu chassi entre 4 opções balanceadas (se for contra a CPU, a escolha do robô adversário e suas ações no turno são geradas via sorteio pseudoaleatório).
  4. **Rodadas de Ação:** 
     - No modo 2 jogadores: o Jogador 1 insere sua ação em segredo, a tela rola para ocultar a jogada e o Jogador 2 insere a sua ação.
     - No modo contra CPU: o jogador insere sua ação e o computador sorteia sua jogada imediatamente via `syscall 42`.
  5. **Resolução de turno.** Após receber as duas escolhas, o programa aplica custos e recargas, calcula a **Sobrecarga** e resolve os ataques e bloqueios. O jogo mostra os efeitos do combate e apresenta as energias atualizadas na rodada seguinte.

---

## 3. Entradas, Processamento e Saídas Esperadas com Exemplo de Uso
- **Entradas:**
  - Modo de jogo: `1` (2 Jogadores) ou `2` (Contra o Computador).
  - Semente do gerador aleatório: inteiro positivo (ex: `1234`) para reprodutibilidade ou `-1` para semente baseada no tempo do sistema.
  - Seleção de chassi: inteiros de `1` a `4`.
  - Ação no turno: `1` (Atacar), `2` (Defender), `3` (Recarregar) ou `0` (Sair).
- **Processamento:**
  - Inicialização do gerador de números pseudoaleatórios com `syscall 40` (set seed) a partir do valor informado ou obtido via `syscall 30` (time).
  - Geração de jogadas da CPU via `syscall 42` (random range).
  - Consulta aos vetores de atributos na seção `.data`.
  - Cálculo de custos de energia e acúmulo de recarga.
  - Teste de Sobrecarga após custos e recargas. Se a energia for maior que `40`, `sll` dobra o dano causado e um multiplicador de 2 dobra o dano sofrido.
  - Verificação de escudo/bloqueio defensivo (dano zerado se ação do defensor for `2`).
  - Atualização do estado e verificação de fim de jogo (`energia <= 0`).
- **Saídas:**
  - Menu inicial de seleção de modo e configuração da semente.
  - Painéis informativos com o estado da energia de cada jogador.
  - Alerta de Sobrecarga, mensagens de dano e bloqueio.
  - Mensagem de vitória ou empate.
- **Exemplo de uso.** A sequência `2`, `42`, `1`, `1`, `0` ativa o modo CPU, fixa a semente em 42, escolhe o Equilibrado, ataca na primeira rodada e desiste na segunda. Com essa semente, a CPU sorteia o Tanque e ataca na primeira rodada. O jogador causa 8 de dano e recebe 5, começando a segunda rodada com 31 de energia.

---

## 4. Como os Requisitos de MIPS Serão Incorporados
1. **Estruturas de dados.** Dois vetores de seis palavras guardam o identificador, os quatro atributos do chassi e a energia atual. O código acessa os campos por deslocamento em bytes.
2. **Procedimentos modulares.** A configuração, a leitura validada de entradas, a exibição e a resolução do turno têm rotinas dedicadas. A [ficha técnica](ficha-tecnica.md) lista os procedimentos e suas responsabilidades.
3. **Pilha e convenção de registradores.** As rotinas de entrada que chamam `ler_inteiro` guardam `$ra` na pilha. `imprimir` preserva `$s0`, e `resolver_turno` preserva `$ra` e `$s0` a `$s5`.
4. **Chamadas de Sistema (Syscalls) Avançadas:**
   - `syscall 40` (`set seed`) para inicializar o gerador RNG.
   - `syscall 42` (`random int range`) para geração de decisões e seleções da CPU de forma eficiente.
   - `syscall 30` (`time`) para capturar o tempo de sistema de 64 bits (usando os 32 bits menos significativos em `$a0` como semente) caso o usuário opte por `-1`.
5. **Instruções e Decisões:** Mínimo de 100 instruções úteis de máquina, com saltos condicionais (`beq`, `bgt`, `blez`) para validação de entrada, fluxo de IA/CPU e lógica do jogo.
6. **Mecânica com Shift Bitwise:** Uso do operador `sll` para dobrar eficientemente valores de dano na mecânica de sobrecarga.

---

## 5. Escopo Mínimo e Divisão Inicial de Tarefas
- **Escopo Mínimo:**
  - Jogo funcional no MARS 4.5 com modos PvP e PvE (contra Computador).
  - Sistema de semente (RNG reproduzível ou semente dinâmica por timestamp via syscall).
  - 4 chassis disponíveis.
  - 3 ações de combate por rodada + opção de saída limpa.
  - Tratamento de entradas inválidas.
  - Relatório de status e detecção de vitória/empate.

### Divisão de tarefas registrada

O histórico do projeto registra as seguintes frentes de implementação.

- Arthur Romano da Luz iniciou o Assembly e implementou o motor de combate e as condições de vitória ou empate.
- Felipe Gabriel de Santana implementou o armazenamento e a impressão dos chassis.
- João Victor Assaoka Ribeiro trabalhou na proposta, no protótipo em C, nos modos de jogo, na semente, na ocultação das jogadas e na documentação dos testes.
- Luís Felipe Salgado Mitidieri revisou o código e trabalhou no tratamento de entradas de texto nos menus, com apoio do Codex.

A divisão planejada no início e a frente de Paulo Felipe Crot Ramos dependem de confirmação do grupo.
