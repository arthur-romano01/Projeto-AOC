# Registro de Testes: AOCalipse (MIPS Assembly)

Este documento descreve os 3 casos de testes reproduziveis do projeto **AOCalipse**, abrangendo os tres cenarios exigidos pela disciplina de Arquitetura e Organizacao de Computadores (AOC) - UNIFESP:
1. **Entrada Invalida (Tratamento de Excecoes e Resiliencia)**
2. **Uso Normal (Duelo Tatico, Deducoes de Custos e Bloqueio por Escudo)**
3. **Situacao Limite (Mecanica de Sobrecarga, Dano Duplicado via `sll` e Fim por Bateria Zerada)**

Execute `src/main.asm` no MARS 4.5 com *Delayed branching* desativado, conforme o [README](../README.md). Digite uma entrada por linha. Os resultados observados abaixo foram conferidos pela execução do MARS 4.5 no terminal.

---

## Caso de Teste 1: Entrada Invalida e Desistencia Limpa

### 1. Objetivo do Teste
Verificar se o jogo pede outra entrada após receber texto, linha vazia, inteiro fora do limite de 32 bits ou opção inexistente. Também verifica se `0` no menu de ações encerra a execução com `syscall 10`.

### 2. Entradas Fornecidas
A linha vazia após `nove` corresponde a pressionar Enter sem digitar texto.

```text
nove

2147483648
9
1
0
5
1
2
8
0
```

*Detalhamento das entradas*

- `nove`, linha vazia e `2147483648` são entradas inválidas no menu de modo.
- `9`: Modo de jogo invalido (esperado: rejeitar).
- `1`: Modo de jogo valido (2 Jogadores / PvP).
- `0`: Chassi invalido para o Jogador 1 (esperado: rejeitar).
- `5`: Chassi invalido para o Jogador 1 (esperado: rejeitar).
- `1`: Chassi valido para o Jogador 1 (Equilibrado).
- `2`: Chassi valido para o Jogador 2 (Canhoneiro).
- `8`: Acao invalida para o Jogador 1 na Rodada 1 (esperado: rejeitar).
- `0`: Acao valida para desistir / sair da partida.

### 3. Resultado Esperado
- O sistema rejeita `nove`, a linha vazia, `2147483648` e `9`. Em cada tentativa, exibe `[ERRO] Opcao invalida! Digite 1 ou 2.` e pede o modo novamente.
- O sistema aceita o `1` e solicita o chassi do Jogador 1.
- O sistema rejeita o `0` e o `5`, exibindo `[ERRO] Opcao invalida! Digite um valor entre 1 e 4.` para cada tentativa incorreta.
- O sistema aceita o `1` para o P1 e o `2` para o P2.
- Na Rodada 1, o sistema rejeita a acao `8` exibindo `[ERRO] Acao invalida! Digite 1, 2, 3 ou 0.`
- Ao receber `0`, o sistema exibe `[JOGADOR 1] Desistiu da partida!`, declara a vitoria do Jogador 2 e encerra a execucao com `syscall 10`.

### 4. Resultado Observado
O MARS mostrou quatro erros no menu de modo, dois na seleção do primeiro chassi e um no menu de ações. Após a última entrada, imprimiu `[JOGADOR 1] Desistiu da partida!`, anunciou a vitória do Jogador 2 e exibiu `Fim da partida.`.

### 5. Justificativa Tecnica
`ler_inteiro` usa `syscall 8` para obter a linha antes de convertê-la. Ele devolve `$v1 = 0` se faltar um dígito, houver texto ou a magnitude ultrapassar o limite do inteiro com sinal. O número `9` é convertido com sucesso, mas as comparações do menu rejeitam seu valor. Em todos esses casos, o laço volta ao prompt. A opção `0` é um valor válido no menu de ações e desvia para `desistencia_p1`.

---

## Caso de Teste 2: Uso Normal (Combate, Bloqueio por Escudo e Custos)

### 1. Objetivo do Teste
Validar o ciclo regular de jogo no modo 2 Jogadores: escolha de chassis, inicializacao com 40 pontos de energia para ambos, deducao exata de custos de ataque e escudo defensivo, e confirmacao de que a escolha da Defesa (acao `2`) bloqueia 100% do dano de um Ataque (acao `1`).

### 2. Entradas Fornecidas
```text
1
1
3
1
2
2
1
0
```

*Detalhamento das entradas:*
- `1`: Modo 2 Jogadores.
- `1`: P1 escolhe Chassi Equilibrado (Custo Atk: 4, Dano: 8, Custo Def: 2, Recarga: 10).
- `3`: P2 escolhe Chassi Tanque (Custo Atk: 3, Dano: 5, Custo Def: 1, Recarga: 10).
- **Rodada 1:**
  - P1 escolhe `1` (Atacar): gasta 4 de energia (40 - 4 = 36 pts). Dano emitido = 8.
  - P2 escolhe `2` (Defender): gasta 1 de energia (40 - 1 = 39 pts). Ativa escudo.
- **Rodada 2:**
  - P1 escolhe `2` (Defender): gasta 2 de energia (36 - 2 = 34 pts). Ativa escudo.
  - P2 escolhe `1` (Atacar): gasta 3 de energia (39 - 3 = 36 pts). Dano emitido = 5.
- **Rodada 3:**
  - P1 escolhe `0` (Encerra o teste).

### 3. Resultado Esperado
- Na Rodada 1: P1 consome 4 de energia e ataca; P2 consome 1 de energia ativando escudo. O escudo do Jogador 2 bloqueia totalmente o ataque de P1 (P2 permanece com 39 de energia, sem sofrer dano).
- Na Rodada 2: P1 consome 2 de energia ativando escudo; P2 consome 3 de energia e ataca. O escudo do Jogador 1 bloqueia totalmente o ataque de P2 (P1 permanece com 34 de energia).
- Na Rodada 3: Encerramento limpo por desistencia voluntaria.

### 4. Resultado Observado
A simultaneidade do turno e resolvida de forma atomica pela sub-rotina `resolver_turno`:
```text
-> O escudo do Jogador 2 BLOQUEOU totalmente o ataque!
-> O escudo do Jogador 1 BLOQUEOU totalmente o ataque!
```
Ambos os combatentes tiveram apenas seus custos de acao deduzidos, sem nenhuma reducao de vida decorrente do ataque adversario, comprovando a eficacia total do escudo.

### 5. Justificativa Tecnica
`resolver_turno` desconta o custo da energia no deslocamento `20` do vetor e depois avalia a Sobrecarga. Na etapa de dano, `beq $t2, 2, rt_bloqueio_p2` detecta o escudo do Jogador 2. O desvio evita a subtração do dano e mantém a energia que restou após pagar o custo da defesa. Para o escudo do Jogador 1, a rotina faz a verificação equivalente em `rt_ataque_p2`.

---

## Caso de Teste 3: Situacao Limite (Sobrecarga, Dano Dobrado via `sll` e Morte)

### 1. Objetivo do Teste
Verificar a situação limite em que os robôs ultrapassam o limiar de 40 pontos de energia com a recarga (`3`), entram em Sobrecarga e sofrem dano suficiente para que um termine a rodada com energia `<= 0`.

### 2. Entradas Fornecidas
```text
1
4
2
3
3
1
1
```

*Detalhamento das entradas:*
- `1`: Modo 2 Jogadores.
- `4`: P1 escolhe Reator Instavel (Custo Atk: 5, Dano: 9, Recarga: 16).
- `2`: P2 escolhe Canhoneiro (Custo Atk: 6, Dano: 14, Recarga: 8).
- **Rodada 1 (Disparo da Sobrecarga):**
  - P1 escolhe `3` (Recarregar): 40 + 16 = **56 pts** (> 40 -> Sobrecarga ativa!).
  - P2 escolhe `3` (Recarregar): 40 + 8 = **48 pts** (> 40 -> Sobrecarga ativa!).
  - Os dois recebem o alerta de Sobrecarga. Como ambos recarregam, o dano emitido é zero.
- **Rodada 2 (Combate Devastador):**
  - P1 gasta 5 de energia e fica com 51. O `sll` dobra o dano base de 9 para 18. Com a vulnerabilidade de P2, causa **36 de dano**.
    - Energia P2: 48 - 6 (custo ataque) = 42. Com 36 de dano, vai para **6 pts**.
  - P2 gasta 6 de energia e fica com 42. O `sll` dobra o dano base de 14 para 28. Com a vulnerabilidade de P1, causa **56 de dano**.
    - Energia P1: 51 - 56 = **-5 pts** (atinge `<= 0`).
- **Verificacao de Fim de Jogo:**
  - P1 foi destruido (energia <= 0). Fim automatico de partida.

### 3. Resultado Esperado
- Na Rodada 1, ambas as baterias ultrapassam 40 pontos. Os alertas visuais `[ALERTA] Jogador 1 em SOBRECARGA!` e `[ALERTA] Jogador 2 em SOBRECARGA!` sao exibidos.
- Na Rodada 2, P1 causa 36 de dano em P2, e P2 causa 56 de dano em P1.
- No inicio da Rodada 3, a instrucao `blez` detecta que a energia de P1 e `-5` (`<= 0`) e desvia para `verificar_vencedor`, anunciando `>>> VITORIA DO JOGADOR 2! Parabens! <<<` e encerrando com `syscall 10`.

### 4. Resultado Observado
O programa ativou as mensagens de sobrecarga na Rodada 1. Na Rodada 2, ambos causaram o dano massivo duplicado. Ao iniciar a verificacao da rodada seguinte, a condicao `blez $t1, verificar_vencedor` disparou imediatamente, declarando a vitoria do Jogador 2 sem solicitar novas jogadas.

### 5. Justificativa Tecnica
`resolver_turno` carrega o dano base apenas para quem atacou. Depois, usa `sll` para dobrar o dano emitido pelos robôs em Sobrecarga e `mul` para aplicar o multiplicador de dano sofrido de cada alvo. No início de `loop_rodada`, `blez` detecta energia esgotada e desvia para `verificar_vencedor`.

## Verificação complementar da CPU com semente fixa

Execute duas partidas com a mesma sequência, um número por linha.

```text
2
42
1
1
0
```

O modo CPU usa `42` como semente. P1 escolhe o Equilibrado, ataca na primeira rodada e desiste na segunda. Nas duas execuções, o MARS sorteou o chassi `3` (Tanque), a CPU atacou na primeira rodada, os golpes causaram `8` e `5` de dano e a saída foi idêntica. `configurar_semente` inicializa o gerador `0` com `syscall 40`, e os dois sorteios usam esse gerador com `syscall 42`.
