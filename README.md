# Modbus Devices

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://github.com/mho-co/modbus-devices/blob/master/README.en.md)

> [!WARNING]
> **Repositório sem manutenção.** Os mapas e programas foram escritos para o software v1 dos equipamentos MHO Keeper e ficam aqui só como referência. O software v2 não lê estes arquivos `mbclient.json` direto: veja como [migrar do Modbus v1 para o v2](https://docs.mhott.com/docs/iot-devices/system/basic/protocols/modbus-v1-migration).
>
> **Não use os arquivos que escrevem no equipamento em motores, válvulas ou outras cargas reais.** Alguns têm falhas conhecidas, listadas abaixo. Confira qualquer endereço no manual do fabricante e teste em bancada, sem a carga ligada.
>
> Para um projeto novo, use a [documentação atual do Modbus](https://docs.mhott.com/docs/iot-devices/system/basic/protocols/modbus-client). As páginas pedem login.

## Falhas conhecidas

| Equipamento | O que pode acontecer |
|---|---|
| [Danfoss VLT AQUA FC 202](<devices/manufacturers/Danfoss/Drivers/VLT AQUA Drive FC202>) | Os comandos de partida e parada não funcionam: mandar parar pode não parar o motor. Tensão, corrente, rotação e alarmes não são lidos. |
| [Waveshare 8ch Current Output](<devices/manufacturers/waveshare/8ch Current Output>) | O programa manda 20 mA no canal 1 sempre que o equipamento liga. |
| [Keeper como Modbus Server](devices/manufacturers/MHO/Keeper) | Se o mestre para, as saídas ficam no último estado. |
| [Keeper como Modbus Client](devices/manufacturers/MHO/Keeper) | Quando o mestre reinicia, ele desliga as 16 saídas do outro Keeper até o programa escrever de novo. |
| [Phoenix Contact EEM-EM355](<devices/manufacturers/Phoenix Contact/Energy meters/EEM-EM355 2908578>) | O mapa não corresponde ao manual: as leituras falham ou saem erradas. |
| [WEG SSW900](<devices/manufacturers/WEG/Softstarter/SSW900>) | A corrente sai errada, porque falta o word-swap. |
| [Novus NP785-05](devices/manufacturers/Novus/NP785-05) | O programa é de um sensor de temperatura e umidade, não de pressão. |

Os outros mapas não têm garantia de estar corretos.

Repositório com documentação e arquivos padronizados para leitura de arquivos modbus em equipamentos comerciais de diversos fabricantes. O objetivo deste repositório é centralizar manuais de modbus e resumir os parâmetros de comunicação necessários para estabelecer a comunicação. 

Os parâmetros de comunicação (endereços e formato dos dados) são baseados na documentação do [modbus.org](https://modbus.org) e definidos como sendo normal quando os dados estão dispostos no formato big-endian e começam no endereço 0. As definições são as mesmas interpretadas pelo software modbus poll por exemplo. 

Equipamentos listados:
- Medidores de energia;
- Medidores de vazão;
- Inversores de frequência.

<br>

<br>

## Linha MHO Keeper
Para maiores informações consultar base de conhecimento [docs.mhoeng.com](https://docs.mhoeng.com/docs/2keeper/config_adv/config_modbus_rtu/ligacoes)
### Ligações Fisicas
- A: Positivo da comunicação, deve ser conectado com os outros positivos da rede;
- B: Negativo da comunicação, deve ser conectado com os outros negativos da rede;
- (-): Referência da comunicação, no Keeper este é o próprio negativo da fonte que alimenta o equipamento. Deve estar conectado com as outras referências dos outros equipamentos da rede.

<br>

### Modo Client
Quando o Keeper opera no modo client (master na antiga nomenclatura) ele irá interpretar os registros da seguinte forma:

- base 0. Os endereços são interpretados como início em 0. Esse é o valor que será escrito na mensagem de requisição Modbus;
- Dados no modo big-endian, para ativar o modo litle-endian basta configurar word-swap. Caso precise, também estão disponíveis byte-swap e doubleword-swap.

<br>

### Modo Server
Quando o Keeper opera no modo server (slave na antiga nomenclatura), o client que está requisitando os dados deverá interpretar os registros da seguinte forma:

- base 0. Os endereços são interpretados como início em 0. Esse é o valor que será escrito na mensagem de requisição Modbus;
- Dados no modo big-endian, para ativar o modo litle-endian basta configurar word-swap. Caso precise, também estão disponíveis byte-swap e doubleword-swap.