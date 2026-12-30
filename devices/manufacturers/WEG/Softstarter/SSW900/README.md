# SSW900

> [!WARNING]
> **A corrente lida com este `mbclient.json` sai errada.** O manual envia primeiro a parte menos significativa do valor de 32 bits, então essa leitura precisa de word-swap (`"ws": true`), que o arquivo não tem. Sem manutenção.

![artigo](https://static.weg.net/medias/images/h36/h8c/WDC_Soft-Starters_SSW900_1200Wx1200H.jpg)

Softstarter SSW900


[Website WEG](https://www.weg.net/catalog/weg/BR/pt/Automa%C3%A7%C3%A3o-e-Controle-Industrial/Controls/Partida-e-Prote%C3%A7%C3%A3o-de-Motores/Soft-Starters/Uso-geral/Soft-Starter-SSW900/Soft-Starter-SSW900/p/MKT_WDC_BRAZIL_SOFT-STARTER_SSW900)

Necessário módulo de comunicação RS485.

- Página 6-4 descreve os parametros da porta de comunicação;


## Ligação Elétrica

Keeper........WEG SSW900 <br/>
A <-----------> B+ <br/>
B <-----------> A- <br/>
(-) <-----------> COM

<br/>

## Método de comunicação
Não é necessário deslocar os endereços. Sem necessidade de alterar formato de leitura.
- Byte-swap: `não`;
- Word-swap: `não`;
- DoubleWord-swap: `não`.