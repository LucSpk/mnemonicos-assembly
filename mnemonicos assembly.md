| Categoria                  | Mnemônico | Descrição Técnica                                                                 | Exemplo em Assembly                               |
|--------------------------|----------|-----------------------------------------------------------------------------------|--------------------------------------------------|
| **Transferência de dados** | MOV      | Copia dados entre registradores, memória ou imediato.                              | MOV AX, BX        ; AX ← BX                      |
|                          | PUSH     | Empilha um valor no topo da stack (SP/ESP/RSP é decrementado automaticamente).     | PUSH AX           ; empilha AX                   |
|                          | POP      | Desempilha valor do topo da stack.                                                | POP BX            ; BX ← topo da pilha           |
|                          | XCHG     | Troca o conteúdo de dois operandos sem registrador auxiliar.                       | XCHG AX, DX       ; AX ↔ DX                      |
|                          | LEA      | Carrega o endereço efetivo de um operando na memória (não acessa memória).         | LEA SI, [BX+DI]   ; SI ← endereço BX+DI          |
| **Aritmética**           | ADD      | Soma operando fonte ao destino, com flags atualizadas.                             | ADD AX, 5         ; AX ← AX + 5                  |
|                          | SUB      | Subtrai operando fonte do destino, com flags atualizadas.                          | SUB BX, AX        ; BX ← BX - AX                 |
|                          | MUL      | Multiplicação sem sinal: AX ← AX * operando / DX:AX recebe resultado ampliado.     | MUL CX            ; DX:AX ← AX * CX              |
|                          | DIV      | Divisão sem sinal: quociente e resto distribuídos em registradores padrão.        | DIV CX            ; AX ← quociente, DX ← resto   |
|                          | INC      | Incrementa operando (soma 1).                                                     | INC CX            ; CX ← CX + 1                  |
|                          | DEC      | Decrementa operando (subtrai 1).                                                  | DEC DX            ; DX ← DX - 1                  |
| **Lógicas / Bitwise**    | AND      | Faz operação lógica AND bit a bit.                                                | AND AX, 0Fh       ; limpa bits altos de AX        |
|                          | OR       | Faz operação lógica OR bit a bit.                                                 | OR BX, 1          ; força bit menos significativo |
|                          | XOR      | Faz operação lógica XOR bit a bit.                                                | XOR AX, AX        ; zera AX                      |
|                          | NOT      | Inverte todos os bits do destino (bitwise NOT).                                   | NOT CX            ; CX ← ¬CX                     |
|                          | SHL      | Desloca bits à esquerda, inserindo 0 à direita (equivale a ×2 por bit).           | SHL AX, 1         ; AX ← AX * 2                  |
|                          | SHR      | Desloca bits à direita lógico (insere 0 à esquerda).                              | SHR BX, 1         ; BX ← BX / 2                  |
| **Controle de Fluxo**    | JMP      | Salto incondicional para um rótulo.                                               | JMP fim           ; vai para `fim`               |
|                          | JE / JZ  | Salta se Zero Flag = 1 (resultado foi 0).                                         | CMP AX, BX \n JE iguais ; salta se AX = BX       |
|                          | JNE / JNZ| Salta se Zero Flag = 0 (resultado ≠ 0).                                           | CMP AX, BX \n JNE dif ; salta se AX ≠ BX         |
|                          | LOOP     | Decrementa CX e salta enquanto CX ≠ 0.                                            | MOV CX, 10 \n L1: ... \n LOOP L1                 |
|                          | CALL     | Chama subrotina (empilha endereço de retorno).                                    | CALL funcao       ; executa função              |
|                          | RET      | Retorna de subrotina (desempilha endereço de retorno).                            | RET               ; volta para chamador         |
| **Sistema / Interrupções** | INT    | Executa interrupção de software (modo real ou protegido).                          | INT 0x21          ; chamada DOS                 |
|                          | SYSCALL | Chamada direta ao kernel (modo 64-bit).                                           | SYSCALL           ; syscall Linux               |
|                          | HLT     | Pausa CPU até próxima interrupção hardware.                                       | HLT               ; halt                        |
|                          | NOP     | Instrução vazia (não altera estado).                                              | NOP               ; no operation                |
