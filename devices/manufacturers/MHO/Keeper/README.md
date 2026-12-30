# Keeper

> [!WARNING]
> **Não use estes exemplos com cargas reais.**
>
> `main-server.js` libera todas as saídas, inclusive as de erro, para o mestre da rede e não verifica a comunicação. Se o mestre para, as saídas ficam no último estado.
>
> `mbclient.json` escreve nas 16 saídas do outro Keeper o tempo todo, começando em desligado. Quando o mestre reinicia, ele desliga de uma vez todas as que o outro Keeper liberou, até o programa escrever de novo.
>
> Conferido no código do software v1, não testado em equipamento físico.


## Ligação Elétrica

Keeper........Keeper <br/>
A <-----------> A <br/>
B <-----------> B <br/>
(-) <-----------> (-)

<br/>


## Configurações Extras
Para entrar no modo de configuração é necessário inserir a senha. A senha padrão de fábrica é 1000.

<br/>

## Método de leitura
Não é necessário deslocar os endereços. Sem necessidade de alterar formato de leitura.
- Deslocamento de registradores: `0`;
- Byte-swap: `não`;
- Word-swap: `não`;
- DoubleWord-swap: `não`.