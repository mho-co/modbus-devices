# UTG21-DR

### NÃO TESTADO!

Medidor ultrassônico de vazão em canal aberto ou calha Parshall com indicação em painel.

Código do artigo: UTG21-DR

## Ligação Elétrica

Keeper........UTG21-DR <br/>
A <-----------> A <br/>
B <-----------> B

<br/>

## Configurações do Medidor

Configuração padrão da comunicação serial: **4800 8N1** (8 bits de dados, sem paridade, 1 stop bit).

Todos os parâmetros abaixo são configuráveis pelo menu do medidor (consulte o manual para detalhes):
- Velocidade (P51): `4800` baud (opções: 1200, 2400, 4800, 9600, 19200);
- ID de comunicação (P50): `1` (range: 1~99);
- Protocolo (P52): `Modbus RTU`;
- Sequência de ponto flutuante (P53): `1234` (padrão IEEE754, opções: 1234, 4321, 3412, 2143).

Senha padrão para configuração: `1000`. Senha para parâmetros avançados: `0101`.

<br/>

## Unidades de leitura
A unidade da vazão instantânea é configurável pelo parâmetro P35 do medidor:
- `M3/h` (padrão);
- `M3/s`;
- `L/s`.

O volume total (totalizador) é sempre em `m3`.

## Método de leitura
Os registradores utilizam formato Float IEEE754 (32 bits / 2 registradores). Não é necessário deslocar os endereços.
- Deslocamento de registradores: `0`;
- Byte-swap: `não`;
- Word-swap: `não`;
- DoubleWord-swap: `não`.
