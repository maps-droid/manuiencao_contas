Sistema de Manutenção de Contas

Projeto desenvolvido em linguagem C utilizando arquivos binários.

Descrição

O sistema permite realizar operações de manutenção de contas de clientes,
armazenando os dados em um arquivo binário com registros de tamanho fixo.

Funcionalidades

Cadastrar cliente em uma posição específica
Consultar cliente pelo número da conta
Atualizar saldo
Encerrar conta
Listar clientes
Restaurar leitura do arquivo usando rewind()
Encerrar programa

Conceitos utilizados

Arquivos binários
fopen()
fread()
fwrite()
fseek()
rewind()

Compilação

gcc index.c -o contas

Execução

./contas