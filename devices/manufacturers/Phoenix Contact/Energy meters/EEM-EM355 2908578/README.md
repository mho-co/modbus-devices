# EEM-EM355

> [!WARNING]
> **O `modbusclient.json` não corresponde ao manual deste medidor, e as leituras falham ou saem erradas.** O arquivo lê valores float com a função 04 nos endereços 0 e 72. No manual, a função é a 03, os endereços 0 e 72 guardam números inteiros e os valores float começam no 4096.
>
> Conferido no manual do fabricante e no código do software v1, não testado em equipamento físico.

![artigo](https://caas.phoenixcontact.com/caas/v1/stable/media/221670/full/b408?format=jpg)

Multimedidor de energia Phoenix Contact.

Código do artigo: 2908578

[Website Phoenix Contact](https://www.phoenixcontact.com/pt-br/produtos/equipamento-de-medicao-eem-em355-2908578)


## Ligação Elétrica

Keeper........Phoenix <br/>
A <-----------> RS485-(+) <br/>
B <-----------> RS485-(-)

<br/>

## Método de leitura
Necessário deslocar um endereço para baixo (-1). Sem necessidade de alterar formato de leitura.
- Byte-swap: `não`;
- Word-swap: `não`;
- DoubleWord-swap: `não`.