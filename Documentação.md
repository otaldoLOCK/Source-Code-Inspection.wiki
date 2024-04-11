TICKET MACHINE - INSPEÇÃO

PROF. CALEBE DE PAULA BIANCHINI

*    1 Engenharia de Requisitos

As estações de trem frequentemente fornecem máquinas de vender bilhetes que imprimem
um bilhete quando um cliente insere a quantia correta para pagar a passagem. As
máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda
sua operação.

*    1.1 Catálogo dos Atores

Ator Descrição

Cliente Usuário da máquina de vender bilhetes.

*    1.2 Diagrama dos Casos de Uso

![image](https://github.com/otaldoLOCK/Source-Code-Inspection/assets/146794982/99c07638-4729-4b09-8f8c-b6ae4d24fd7a)

*    1.3 Especificação dos Casos de Uso 

*    1.3.1 CSU01 – Inserir dinheiro

Identificador CSU01

Nome Inserir dinheiro

Atores Cliente

Sumário Uma quantia de dinheiro é inserida na máquina. É importante

ressaltar que essa quantia sempre é representada por uma única

nota de papel-moeda.

Complexidade Médio

Regras de Negócio N/D

Pré-condições N/D

Pós-condição O valor inserido é adicionado ao saldo total disponível.

Pontos de Inclusão N/D

Pontos de Extensão N/D

  1. O Cliente insere uma nota de papel-moeda.
  2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.
  3. O Sistema valida a nota de papel-moeda inserida.
  4. O Sistema valida o valor da nota de papel-moeda
  5. O Sistema adiciona o valor ao saldo disponível.
  6. O Sistema informa que a nota de papel-moeda foi aceita.
  7. O sistema informa o saldo atual. Caso de Uso é encerrado.

*    Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.


  1. O Sistema devolve a nota de papel-moeda.

  2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida.

  3. O Cliente retira a nota de papel-moeda.

  4. Volta ao passo 6 do Fluxo Principal.

*    1.3.2 CSU02 – Solicitar bilhete

Identificador CSU02

Nome Solicitar bilhete

Atores Cliente

Sumário Um único bilhete de transporte é impresso.

Complexidade Fácil

Regras de Negócio N/D

Pré-condições N/D

Pós-condição Um bilhete é impresso e seu valor é debitado do saldo
disponível.

Pontos de Inclusão N/D

Pontos de Extensão N/D

  1. O Cliente solicita impressão do bilhete de transporte.

  2. O Sistema verifica o saldo e emite o bilhete.

  3. O Sistema debita o valor do Ticket no saldo

  4. O sistema informa o saldo atual. Caso de Uso é encerrado.

*    Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.

  1. O Sistema informa que o saldo é insuficiente.

  2. Volta ao passo 4 do Fluxo Principal.

*    Fluxo de Exceção 2: 2a. O Sistema não tem bilhete suficiente.

  1. O Sistema informa que não tem bilhete para imprimir

  2. O Sistema não debita o valor.

  3. Volta ao passo 4 do Fluxo Principal.

*    1.3.2 CSU03 – Solicitar troco

Identificador CSU03

Nome Solicitar troco

Atores Cliente

Sumário O troco é devolvido. Vale ressaltar que o troco também é em
nota de papel-moeda.

Complexidade Fácil

Regras de Negócio N/D

Pré-condições N/D

Pós-condição O valor em nota de papel-moeda é devolvido e o saldo
disponível é zerado.

Pontos de Inclusão N/D

Pontos de Extensão N/D

  1. O Cliente solicita devolução do saldo restante como troco.

  2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda.

  3. O Sistema zera o valor do saldo.

  4. O sistema informa o saldo atual. Caso de Uso é encerrado.

*    1.4 Protótipos
*    1.4.1 

Tela principal

![Captura de tela 2024-04-10 215010](https://github.com/otaldoLOCK/Source-Code-Inspection/assets/146794982/1398fd84-bceb-40a0-a7a7-ba0123d577cd)

*    2 Projeto Orientado a Objetos

*    2.1 Diagrama de Classes Principal

![Captura de tela 2024-04-10 215148](https://github.com/otaldoLOCK/Source-Code-Inspection/assets/146794982/15899591-e1ec-4ddd-aa3b-c17b74077a75)


*    2.2 Diagrama de Classes de interação

![image](https://github.com/otaldoLOCK/Source-Code-Inspection/assets/146794982/f8fbbd98-697a-447f-9dc4-d1b01edece59)

*    2.3 Diagrama de Sequência – Inserir dinheiro

![image](https://github.com/otaldoLOCK/Source-Code-Inspection/assets/146794982/43665ebd-da56-4b7f-a53e-cbe21e17f859)

*    2.4 Diagrama de Sequência – Solicitar bilhete

![image](https://github.com/otaldoLOCK/Source-Code-Inspection/assets/146794982/9df3eb8b-f96e-42a3-8c72-290b2a659936)

*    2.5 Diagrama de Sequência – Solicitar troco

![image](https://github.com/otaldoLOCK/Source-Code-Inspection/assets/146794982/396a85c0-85ce-4c99-8a4c-199472a1d0cc)

É importante salientar que estes diagramas representam apenas o fluxo principal dos casos
de uso.


