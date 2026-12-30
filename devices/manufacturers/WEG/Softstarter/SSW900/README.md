# SSW900

> [!WARNING]
> **A corrente lida com este `mbclient.json` sai errada.** Ela ocupa 32 bits e o manual coloca a parte menos significativa primeiro, e o arquivo não corrige essa ordem, ao contrário do que diz o fim desta página. Uma corrente de 2,3 A (valor 23) é lida como 1507328. No software v1, a correção é usar `"bs": true` e `"ws": true` juntos: só `ws` também dá valor errado.
>
> Conferido no manual do fabricante e no código do software v1, não testado em equipamento físico.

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