# WAVESHARE 8CH ANALOG OUTPUT

> [!WARNING]
> **Não rode o `main.js` com uma carga ligada.** Ele manda o valor 20000 (20 mA, segundo o comentário do programa) no canal 1 sempre que o programa roda, sem nenhuma condição. Uma válvula ou um inversor nesse canal pode ir a 100% assim que o Keeper liga.
>
> Conferido no código do software v1 e em simulação, não testado em equipamento físico.

![artigo](https://www.waveshare.com/w/upload/b/b6/Modbus_RTU_Analog_Output_8CH-01.jpg)

Módulo com 8 saídas analógicas 0 a 20 mA.

[Website Waveshare](https://www.waveshare.com/wiki/Modbus_RTU_Analog_Output_8CH)


## Ligação Elétrica

Keeper........Waveshare <br/>
A <-----------> A+ <br/>
B <-----------> B- <br/>
(-) <-----------> GND

<br/>

## Configurações
O equipamento tem as seguintes configurações default:
- 8N1;
- Endereço: 1.

## Método de leitura
Sem necessidade de deslocar endereços. Sem necessidade de alterar formato de leitura.
- Byte-swap: `não`;
- Word-swap: `não`;
- DoubleWord-swap: `não`.