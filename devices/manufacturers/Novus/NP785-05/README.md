# NP785-05

> [!WARNING]
> **O `main.js` não serve para este sensor.** Ele é igual ao programa de um sensor de temperatura e umidade, e os valores que mostra não são de pressão.
>
> Conferido no código do software v1 e em simulação, não testado em equipamento físico.


![artigo]()

Sensor de pressão diferencial.

Código do artigo:  NP785-05

[Website]()


## Ligação Elétrica

Keeper........Sensor <br/>
A   <-----------> A <br/>
B   <-----------> B <br/>
(-) <-----------> (-) <br/>



<br/>

## Método de leitura
Não é necessário deslocar os endereços. Sem necessidade de alterar formato de leitura.
- Deslocamento de registradores: `0`;
- Byte-swap: `não`;
- Word-swap: `não`;
- DoubleWord-swap: `não`.