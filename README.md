# Projeto Calculadora Cliente-Servidor com Sockets em C

Neste projeto usaremos o socket com TCP junto com o select() para criar uma calculadora
**cliente-servidor** em C, em que o cliente envia a operação que deseja realizar, o
servidor calcula e retorna o resultado ao cliente respectivo.

## Objetivos

### Socket

 - Servidor deve aceitar multiplas conexões usando o select()
 - Cliente deve ler automaticamente o input do usuário (stdin) e o socket deverá enviar corretamente a mensagem ao servidor
 - Servidor deverá identificar clientes desconectados

### Calculadora

 - Servidor deverá validar a entrada
 - Servidor deverá realizar a operação desejada

## Estrutura

 - `chat_server.c`: servidor multi clientes / cálculos da calculadora
 - `chat_client.c`: cliente interativo
 - `Makefile`: compilação e execução do server e do client

## Como utilizar (cliente)

Formato de mensagem válida
```
<OP> A B\n
```
Onde:
- `<OP> ∈ {ADD, SUB, MUL, DIV}`
- `A, B` são números reais no formato decimal com ponto (ex.: `2`, `-3.5`, `10.0`).

## Como compilar e executar

Para o servidor:

```bash
make run-server
```

Para o cliente:

```bash
make run-client
```