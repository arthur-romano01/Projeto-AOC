# Ficha técnica do AOCalipse

## Objetivo e fluxo

AOCalipse é um duelo por turnos em Assembly MIPS no MARS 4.5. Os participantes escolhem um chassi e começam com 40 pontos de energia, que representam bateria e vida. Há um modo local para dois jogadores e outro contra uma CPU que sorteia o chassi e as ações.

1. `main` lê o modo, configura a semente quando há CPU e inicializa os dois chassis em `salva_array`.
2. `loop_rodada` verifica se os robôs ainda têm energia positiva, mostra o estado e armazena as duas ações. No modo local, linhas em branco deslocam a primeira jogada no terminal. A opção `0` no menu de ações encerra a partida por desistência.
3. `resolver_turno` aplica custos ou recargas, verifica a Sobrecarga e resolve ataques e defesas. A Sobrecarga é calculada sobre a energia ajustada. Acima de 40, `sll` dobra o dano emitido e o multiplicador de dano sofrido passa a 2. A defesa bloqueia todo o dano. Na volta para `loop_rodada`, `verificar_vencedor` anuncia vitória ou empate se houver energia igual ou inferior a zero.

## Estruturas de dados

Em `.data`, `chassi_j1` e `chassi_j2` reservam 24 bytes cada. O código usa `lw` para ler e `sw` para modificar as palavras de 32 bits.

| Deslocamento | Campo | Deslocamento | Campo |
| ---: | --- | ---: | --- |
| 0 | ID do participante | 12 | Custo da defesa |
| 4 | Custo do ataque | 16 | Ganho da recarga |
| 8 | Dano base | 20 | Energia atual |

`p1_acao` e `p2_acao` guardam as escolhas da rodada. `modo_jogo` e `semente_rng` guardam a configuração. `entrada` é um buffer de 64 bytes para a leitura de uma linha. `tabela_chassi` contém o texto do menu. Os perfis numéricos são definidos nos rótulos `chassi1` a `chassi4`.

## Procedimentos em `src/main.asm`

| Procedimento | Responsabilidade e convenção |
| --- | --- |
| `configurar_modo` | Valida `1` ou `2`, grava o modo e o devolve em `$v0`. |
| `configurar_semente` | Valida a semente e inicializa o gerador. Com `-1`, usa o relógio. |
| `ler_inteiro` | Lê uma linha com `syscall 8`, converte o inteiro e devolve o valor em `$v0` e o indicador de sucesso em `$v1`. |
| `obter_acao_valida` | Repete o menu até receber uma ação de `0` a `3` e retorna o código em `$v0`. |
| `imprimir` | Recebe o endereço do chassi em `$a0`, mostra os campos e preserva `$s0` na pilha. |
| `ocultar_terminal` | Emite 25 quebras de linha. |
| `resolver_turno` | Lê as ações e atualiza as energias em memória. Preserva `$ra` e `$s0` a `$s5` na pilha. |

`configurar_modo`, `configurar_semente` e `obter_acao_valida` salvam `$ra` antes de chamar `ler_inteiro`. Os laços de validação repetem a leitura no mesmo quadro da pilha. `jr $ra` devolve o controle ao chamador.

## Localização dos requisitos técnicos

| Requisito | Onde verificar |
| --- | --- |
| Execução no MARS e interação | `main`, `ler_inteiro`, `imprimir` e instruções no [README](../README.md). |
| Decisões, repetições e estado | `loop_rodada`, laços de validação, `resolver_turno` e `verificar_vencedor`. |
| Estrutura de dados | `chassi_j1`, `chassi_j2`, inicialização em `salva_array` e atualização em `resolver_turno`. |
| Parâmetros, retornos e pilha | Argumento em `imprimir`, retorno em `ler_inteiro` e preservação nos prólogos e epílogos. |
| Entrada inválida e encerramento | `ler_inteiro` verifica formato, sinal e limite de 32 bits. Os menus verificam a faixa de cada opção. `fim_partida` e `encerrar_jogo` usam `syscall 10`. |

O arquivo tem **461 linhas de instrução em `.text`**. A contagem considera uma instrução de origem por linha, incluindo pseudoinstruções, e descarta linhas em branco, comentários, rótulos isolados, diretivas e dados. Um recorte funcional de **103 linhas** inclui 54 do cálculo do turno, 42 da conversão em `ler_inteiro` após a leitura e 7 da inicialização dos campos em `salva_array`. O recorte do turno exclui chamadas de saída, saltos de contingência para ações inválidas e a preparação do dano zero para quem não atacou.

## Contribuições, feedback e fontes

| Integrante | Contribuição registrada |
| --- | --- |
| Arthur Romano da Luz | Esqueleto MIPS, motor de combate, Sobrecarga e condições de vitória ou empate (`72c61c2`, `d09b717`). |
| Felipe Gabriel de Santana | Armazenamento e impressão dos chassis (`441e0e1`). |
| João Victor Assaoka Ribeiro | Proposta revisada, versão de referência em C, modo CPU, semente, ocultação de jogadas, testes, registro de IA e consolidação do README (`045134a`, `67d4a2a`, `0f1bf31`, `ad7472c`, `0b3a13d`, `dd66ac1`). |
| Luís Felipe Salgado Mitidieri | Revisão do código e implementação do tratamento de entradas de texto nos menus, com apoio do Codex (`5955a4c`). |
| Paulo Felipe Crot Ramos | Gravação do vídeo de demonstração (`Demonstração.mp4`). |

O registro do grupo aponta dois ajustes feitos durante o desenvolvimento. A opção `0` passou a permitir a desistência no menu de ações. A rolagem por linhas em branco passou a ocultar a primeira jogada na área visível do terminal.

O produto adapta a ideia de duelo de robôs do enunciado do CRIATHON MIPS. [O relatório de IA](uso-ia.md) descreve o uso do simulador de referência em C e o apoio recebido. A origem da imagem `assets/capa.png` está pendente de confirmação pelo grupo.
