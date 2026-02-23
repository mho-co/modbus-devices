Estrutura do mbclient.json - MHO Keeper
Localização do Arquivo
O arquivo deve ser salvo no diretório /modbus com o nome mbclient.json.

1. Configurações Globais (Primeiro Objeto)
Atributos Obrigatórios
Atributo	Tipo	Descrição	Exemplo
polling	integer	Intervalo entre requisições em milissegundos	500
timeout	integer	Tempo limite de resposta em milissegundos	250
Atributos Opcionais
Atributo	Tipo	Descrição	Padrão
version	integer	Versão do arquivo para controle	Não especificado
Exemplo
json
{
  "polling": 500,
  "timeout": 250,
  "version": 1
}

2. Requisições (Objetos Subsequentes)
Atributos Obrigatórios
Atributo	Tipo	Intervalo	Descrição
sv	integer	1-247	Endereço do equipamento server
fc	integer	1,2,3,4,5,6,15,16	Código da função Modbus
add	integer	-	Endereço do registrador
Atributos Opcionais - Leitura/Escrita
Atributo	Tipo	Descrição	Padrão
qnt	integer	Quantidade de registradores a serem lidos/escritos	1
vla	string/number	Valor inicial a ser escrito (use , para separar valores)	-
bo	integer	Offset de endereço (-2 a 2, normalmente 0, -1 ou 1)	0
fn	string	Nome/descrição da requisição (documentação)	-
Atributos Opcionais - Tipo de Dados
Atributo	Tipo	Valores	Descrição	Padrão
dt	integer	2, 4, 8	Tamanho do registrador: 2=Word (16 bits), 4=Double Word (32 bits), 8=Long Word (64 bits)	2
t	integer	0, 1, 5	Tipo de registrador: 0=Signed Int, 1=Unsigned Int, 5=Float/Precision	0
Atributos Opcionais - Conversão Binária
Atributo	Tipo	Descrição	Padrão
tobin	boolean	Transformar dados em leitura binária	false
binA	string	Array de bits convertido como palavra de status/controle (string de 16 caracteres)	-
Atributos Opcionais - Ordenação de Bytes
Atributo	Tipo	Descrição	Padrão
bs	boolean	Byte swap - inverter ordem de bytes	false
ws	boolean	Word swap - inverter ordem de words	false
dws	boolean	Double word swap - inverter ordem de double words	false
Atributos Opcionais - Pós-processamento
Atributo	Tipo	Descrição	Padrão
mult	number	Valor multiplicador para pós-processar dados	1
sum	number	Valor somador para pós-processar dados	0
smo	boolean	Ordem do pós-processamento: false=(value*mult)+sum, true=(value+sum)*mult	false
3. Códigos de Função Modbus Disponíveis
Código (DEC)	Função
02	Read discrete Inputs
01	Read Coils
05	Write single coils
15	Write multiple Coils
04	Read input Register
03	Read hold Register
06	Write single Register
16	Write multiple Register
4. Padrão de Memória
A linha Keeper segue a padronização de memória Big-Endian:

Word: registrador de 16 bits (2 bytes)
Double word: registrador de 32 bits (4 bytes) = 2 registradores de 16 bits
Long word: registrador de 64 bits (8 bytes) = 4 registradores de 16 bits
5. Exemplos Práticos
Exemplo Mínimo (Apenas Obrigatórios)
json
[
  {
    "polling": 500,
    "timeout": 250,
    "version": 1
  },
  {
    "sv": 1,
    "fc": 3,
    "add": 5
  }
]


Exemplo Completo (CFW500)
json
[
  {
    "polling": 500,
    "timeout": 250,
    "version": 1
  },
  {
    "fn": "cfw500 sw (run, rem, subtensao, falha)",
    "sv": 1,
    "fc": 3,
    "add": 680,
    "binA": "1011000100000000",
    "tobin": true
  },
  {
    "fn": "cfw500 corrente",
    "sv": 1,
    "fc": 3,
    "add": 3,
    "qnt": 1
  },
  {
    "fn": "cfw500 freq",
    "sv": 1,
    "fc": 3,
    "add": 5
  }
]


Exemplo com Múltiplas Requisições
json
[
  {
    "polling": 500,
    "timeout": 250,
    "version": 1
  },
  {
    "sv": 1,
    "fc": 3,
    "add": 0,
    "qnt": 3,
    "t": 5,
    "dt": 4
  },
  {
    "sv": 1,
    "fc": 3,
    "add": 14,
    "qnt": 2,
    "t": 5,
    "dt": 4
  }
]
