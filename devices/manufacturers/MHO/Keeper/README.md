# Keeper

> [!WARNING]
> **Não use estes exemplos com cargas reais.** Exemplos antigos (v1), sem manutenção.
>
> - `main-server.js` libera todas as saídas, inclusive as de erro, para o mestre da rede. Se o mestre para, elas ficam no último estado.
> - `mbclient.json` escreve nas 16 saídas do outro Keeper o tempo todo. Quando o mestre reinicia, ele desliga todas até o programa escrever de novo.
>
> Veja a [documentação atual do Modbus Server](https://docs.mhott.com/docs/iot-devices/system/basic/protocols/modbus-server). A página pede login.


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