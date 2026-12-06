<h1 align="center"> 🚀 AOCalipse 🚀 <br>
  <img src="https://img.shields.io/badge/UNIFESP-Universidade%20Federal%20de%20S%C3%A3o%20Paulo-215a36" alt="UNIFESP">
  <img src="https://img.shields.io/badge/Arquitetura%20e%20Organiza%C3%A7%C3%A3o%20de%20Computadores-2026.2-215a36" alt="AOC 2026.2">
</h1>

## 📖 Apresentação

<img src="assets/capa.png" align="center" width="100%">

**AOCalipse** é um jogo tático de combate em turnos simultâneos em Assembly MIPS, inspirado na proposta de *"Duelo de robôs por turnos"* do CRIATHON MIPS.

- **Objetivo:** Derrotar o robô adversário zerando seus pontos de energia (que funcionam simultaneamente como bateria e vida), gerenciando custos de ataque/defesa, recargas e o risco da **Sobrecarga**.
- **Funcionalidades principais:**
  - **Dois modos de jogo:** `1` (1v1 local no mesmo terminal) e `2` (1 jogador contra CPU com semente fixa ou aleatória via relógio do sistema).
  - **4 chassis personalizáveis:** Equilibrado, Canhoneiro, Tanque e Reator Instável, cada um com atributos distintos.
  - **Ações simultâneas:** Atacar (`1`), Defender (`2`, bloqueando 100% do dano na rodada), Recarregar (`3`) ou Desistir (`0`, encerramento limpo com declaração de vitória ao oponente).
  - **Mecânica de Sobrecarga:** Ultrapassar `40` pontos de energia após custos ou recarga dobra o dano causado (via `sll`) e também dobra o dano recebido.

### Integrantes

| Nome                          |   RA   | Email Institucional        |
| :---------------------------- | :----: | :------------------------- |
| Arthur Romano da Luz          | 168498 | arthur.romano01@unifesp.br |
| João Victor Assaoka Ribeiro   | 168863 | joao.assaoka@unifesp.br    |
| Felipe Gabriel de Santana     | 163713 | felipe.santana@unifesp.br  |
| Paulo Felipe Crot Ramos       | 169055 | paulo.crot14@unifesp.br    |
| Luís Felipe Salgado Mitidieri | 158555 | mitidieri.luis@unifesp.br  |

---

## 🛠️ Como executar

- **Arquivo principal:** `src/main.asm`
- **Simulador:** **MARS 4.5** ([Download oficial](https://github.com/dpetersanderson/MARS/releases/tag/v.4.5.1)) com Java instalado.
- **Configurações obrigatórias no MARS:**
  - `Settings` → **Permit extended (pseudo) instructions and formats**: **Ativado**
  - `Settings` → **Delayed branching**: **Desativado**

### Passos para iniciar

**Pela interface gráfica do MARS:**
1. Abra `src/main.asm` em **File → Open**.
2. Confira as configurações acima no menu **Settings**.
3. Clique em **Run → Assemble** e depois em **Run → Go**.
4. Digite uma opção por linha na aba **Run I/O**.

**Pelo terminal:**
```bash
java -jar "$HOME/Downloads/Mars4_5.jar" nc sm src/main.asm
```
*(Ajuste o caminho do `.jar` conforme sua instalação. Para uma partida rápida, digite `1`, `1`, `3`, `1`, `2`, `0`, um número por linha.)*

### Instruções de interação

1. **Modo de jogo:** `1` para dois jogadores locais; `2` para jogar contra a CPU (informe uma semente inteira `> 0` para repetir sorteios ou `-1` para usar o relógio do sistema).
2. **Seleção de chassi (`1` a `4`):**

| Opção | Chassi              | Custo Ataque | Dano Ataque | Custo Defesa | Recarga |
| :---: | :------------------ | :----------: | :---------: | :----------: | :-----: |
|  `1`  | **Equilibrado**     |      4       |      8      |      2       |   10    |
|  `2`  | **Canhoneiro**      |      6       |     14      |      4       |    8    |
|  `3`  | **Tanque**          |      3       |      5      |      1       |   10    |
|  `4`  | **Reator Instável** |      5       |      9      |      3       |   16    |

3. **Rodadas de ação:**
   - `1` — **Atacar:** consome `Custo Ataque` e aplica `Dano Ataque` se o oponente não defender.
   - `2` — **Defender:** consome `Custo Defesa` e bloqueia todo o dano recebido na rodada.
   - `3` — **Recarregar:** soma `Recarga` à energia atual.
   - `0` — **Desistir:** encerra a partida de forma limpa declarando vitória do oponente.
   - Entradas de texto, linhas vazias, estouro de 32 bits ou opções fora da faixa são rejeitadas com mensagem de erro e nova solicitação.
4. **Sobrecarga:** Se a energia após custo/recarga ficar **acima de 40**, o robô entra em Sobrecarga: seu dano é dobrado com `sll` e o dano sofrido é multiplicado por `2` (podendo chegar a `4x` se ambos estiverem em Sobrecarga).

---

## 🧩 Organização do código

O programa possui **461 linhas úteis de instruções MIPS** na seção `.text` (contando 1 instrução por linha, incluindo pseudoinstruções, e descartando linhas em branco, comentários, rótulos isolados, diretivas e `.data`).

### Principais procedimentos (`src/main.asm`)

| Procedimento | Responsabilidade | Parâmetros / Retorno | Preservação na pilha (`$sp`) |
| :--- | :--- | :--- | :--- |
| `main` | Orquestra modo, semente, seleção de chassis e `loop_rodada` | — | Raiz de execução (`$s1` rodadas, `$s2` ID na seleção) |
| `configurar_modo` | Lê e valida modo (`1` ou `2`) | Grava `modo_jogo`; retorna em `$v0` | Preserva `$ra` |
| `configurar_semente` | Configura RNG (`syscall 40` fixa ou `syscall 30` relógio) | Grava `semente_rng` | Preserva `$ra` |
| `ler_inteiro` | Lê linha (`syscall 8`), valida dígitos, sinal e limite 32 bits | Retorna valor em `$v0` e flag em `$v1` (`1` válido, `0` inválido) | Procedimento folha |
| `obter_acao_valida` | Exibe menu de combate e valida entrada (`0` a `3`) | Retorna ação válida em `$v0` | Preserva `$ra` |
| `imprimir` | Imprime atributos e energia atual do chassi | `$a0` = endereço base do chassi | Preserva `$s0` |
| `ocultar_terminal` | Imprime 25 quebras de linha (`\n`) para sigilo no modo 1v1 | — | Procedimento folha |
| `resolver_turno` | Aplica custos/recargas, checa Sobrecarga (`sll`), resolve bloqueios e danos | Lê `p1_acao`/`p2_acao` e atualiza vetores | Preserva `$ra` e `$s0`–`$s5` |
| `verificar_vencedor` | Avalia energia `<= 0` e anuncia vitória de P1, P2, CPU ou empate | Entrada em `$t1` (P1) e `$t2` (P2) | Encerra com `syscall 10` |

### Estruturas de dados (`.data`)

- **`chassi_j1` e `chassi_j2`:** vetores contíguos de **24 bytes** (6 words de 32 bits) inicializados em `salva_array`:
  - `+0`: ID do jogador (`1` ou `2`) | `+4`: Custo de ataque | `+8`: Dano base | `+12`: Custo de defesa | `+16`: Ganho de recarga | `+20`: Energia atual (inicia em `40`).
- **Demais variáveis:** `p1_acao`, `p2_acao`, `modo_jogo`, `semente_rng` (words), `entrada` (`.space 64` para leitura segura de linha) e `tabela_chassi` (strings do menu).

### Localização dos requisitos técnicos

| Requisito técnico | Localização em `src/main.asm` |
| :--- | :--- |
| Execução no MARS e E/S interativa | `main`, `ler_inteiro`, `imprimir`, `tabela_chassi`, `menu_acao` |
| Decisões e repetições com função real | `loop_rodada`, `seleciona_chassi`, laços de validação, `resolver_turno`, `verificar_vencedor` |
| Vetor / estrutura de dados | `chassi_j1`, `chassi_j2` (`.data`), escrita em `salva_array` e atualização em `resolver_turno` |
| Procedimentos, parâmetros, retornos e pilha (`$sp`) | `imprimir` (`$a0`, `$s0`), `ler_inteiro` (`$v0`/`$v1`), `resolver_turno` (`$ra`, `$s0`–`$s5`), `configurar_modo`, `configurar_semente`, `obter_acao_valida` |
| Tratamento de entradas inválidas e saída limpa | `ler_inteiro` + laços de erro; `desistencia_p1`, `desistencia_p2`, `fim_partida` e `encerrar_jogo` (`syscall 10`) |

Detalhes técnicos completos disponíveis em [docs/ficha-tecnica.md](docs/ficha-tecnica.md).

---

## 🧪 Testes

Todos os cenários foram executados e conferidos no **MARS 4.5** (*Delayed branching* desativado).

| Caso | Entradas / Ações (1 por linha) | Resultado esperado | Resultado observado |
| :--- | :--- | :--- | :--- |
| **1. Funcionamento normal** *(combate, custos e bloqueio)* | `1`, `1`, `3`, `1`, `2`, `2`, `1`, `0` *(1v1; Equilibrado vs Tanque; R1: P1 ataca / P2 defende; R2: P1 defende / P2 ataca; R3: P1 desiste)* | R1 desconta custos (P1=36, P2=39) e escudo de P2 bloqueia ataque; R2 desconta custos (P1=34, P2=36) e escudo de P1 bloqueia ataque; `0` encerra com vitória de P2. | Exatamente conforme esperado: exibiu `O escudo do Jogador 2 BLOQUEOU totalmente o ataque!` na R1, `O escudo do Jogador 1 BLOQUEOU totalmente o ataque!` na R2, e encerrou de forma limpa após `0`. |
| **2. Entrada inválida** *(texto, vazia, overflow e fora da faixa)* | `nove`, *(linha vazia)*, `2147483648`, `9`, `1`, `0`, `5`, `1`, `2`, `8`, `0` | Rejeitar texto, linha vazia, inteiro acima de 32 bits (`2147483648`) e `9` no modo; rejeitar `0` e `5` no chassi; rejeitar `8` na ação; aceitar valores válidos e encerrar no `0`. | `ler_inteiro` impediu crash do MARS, exibiu 4 erros no modo, 2 erros na seleção de chassi e 1 erro na ação, aceitou `1` e encerrou com `[JOGADOR 1] Desistiu da partida!` e `syscall 10`. |
| **3. Situação limite** *(Sobrecarga com `sll`, dano 4x e energia `<= 0`)* | `1`, `4`, `2`, `3`, `3`, `1`, `1` *(1v1; Reator Instável vs Canhoneiro; R1: ambos recarregam; R2: ambos atacam)* | R1: P1 vai a `56` e P2 a `48` (>40, ambos em Sobrecarga); R2: P1 (51) causa `18*2 = 36` em P2 (42→6) e P2 (42) causa `28*2 = 56` em P1 (51→`-5`); R3 detecta `<= 0` via `blez` e declara vitória de P2. | Alertas de Sobrecarga exibidos na R1; danos `36` e `56` aplicados na R2; no início da R3 `blez` desviou para `verificar_vencedor`, exibindo `VITORIA DO JOGADOR 2!` sem pedir novas jogadas. |

Sequências detalhadas e teste adicional da CPU com semente fixa (`42`) estão em [docs/testes.md](docs/testes.md).

---

## 📹 Vídeo

- 🎬 **Demonstração (até 2 min):** [Assistir ao vídeo de demonstração (`Demonstração.mp4`)](./Demonstra%C3%A7%C3%A3o.mp4)
- Mostra a execução completa no MARS 4.5 desde o início da interação até o resultado final de partida.

---

## 👥 Participação dos integrantes

| Integrante | Contribuição no desenvolvimento |
| :--- | :--- |
| **Arthur Romano da Luz** | Esqueleto inicial em MIPS, motor de combate (`resolver_turno`), mecânica de Sobrecarga (`sll`), verificação de vitória/empate (`verificar_vencedor`) e revisão/merge de PRs. |
| **Felipe Gabriel de Santana** | Seleção e armazenamento de atributos dos chassis nos vetores (`chassi1`–`chassi4`, `salva_array`), implementação inicial de `imprimir` e merge inicial. |
| **João Victor Assaoka Ribeiro** | Proposta revisada, simulador de referência em C (`src/main.c`), modo CPU e semente RNG (`configurar_modo`, `configurar_semente`), sigilo com `ocultar_terminal`, desistência limpa, refatoração de `imprimir` com pilha, adequação ASCII, casos de teste, registro de IA e consolidação do `README.md`. |
| **Luís Felipe Salgado Mitidieri** | Revisão final do código, validação robusta de entradas (`ler_inteiro` via `syscall 8` e `obter_acao_valida`), ajuste de registradores salvos (`$s1`/`$s2`) e atualização de ficha técnica e testes. |
| **Paulo Felipe Crot Ramos** | Gravação do vídeo de demonstração (`Demonstração.mp4`). |

---

## 🤖 Uso de IA e outras fontes

- **Google Antigravity IDE (Gemini):** usado na implementação passo a passo de rotinas MIPS a partir de `src/main.c`, resolução semântica de conflitos de merge em `src/main.asm` e organização da documentação final. **Verificação:** revisão linha a linha via `git diff` e execução dos casos de teste no MARS 4.5 e SPIM/SPIN.
- **Codex (OpenAI):** usado na revisão final para identificar pendências, implementar `ler_inteiro` (`syscall 8`) e `obter_acao_valida`, e atualizar a documentação. **Verificação:** execução do Caso 1 (entradas inválidas) e comparação de saídas entre versões no MARS 4.5 em seis sequências de teste.
- **Outras fontes:** Enunciado oficial do *CRIATHON MIPS* ("Duelo de robôs por turnos"), protótipo de referência próprio em C (`src/main.c`) e arte ilustrativa (`assets/capa.png`).

Registro completo em [docs/uso-ia.md](docs/uso-ia.md).

---

## ⚠️ Limitações conhecidas

- No modo local, o terminal imprime 25 quebras de linha (`\n`) para ocultar a última jogada; ainda é possível visualizá-la rolando o histórico do Run I/O para cima.
- O MARS não oferece concorrência nativa para entrada simultânea no mesmo terminal; o programa lê as duas ações em sequência e aplica os efeitos de forma atômica na mesma rodada.
- No modo contra computador, a CPU sorteia ações com probabilidade uniforme (`syscall 42`), sem heurística adaptativa de energia.

---

## 📁 Estrutura do Repositório

```plaintext
Projeto-AOC/
├── README.md               # Documentação completa do trabalho
├── Demonstração.mp4        # Vídeo de demonstração (até 2 minutos)
├── assets/
│   └── capa.png            # Imagem de apresentação
├── src/
│   ├── main.asm            # Código-fonte principal em Assembly MIPS (MARS 4.5)
│   └── main.c              # Protótipo de referência em C
└── docs/
    ├── ficha-tecnica.md    # Detalhes de estruturas, procedimentos e requisitos
    ├── proposta-ideia.md   # Proposta inicial e escopo do projeto
    ├── testes.md           # Casos de teste reproduzíveis detalhados
    └── uso-ia.md           # Registro detalhado de ferramentas de IA e verificações
```
