<br>

# Como rodar o projeto

> ### Antes de tudo, é bom explicar que o database não deve rodar de forma isolada. É necessário utiliza-lo como um submodulo do Backend



***
#### AVISO: O firewall da Fatec impede a conexão com o Banco de dados (Tanto o de Desenvolvimento quanto o de Produção)
***

<br>

## Requisitos
 Como o sistema por padrão se conecta ao banco de desenvolvimento, é nescessário seguir alguns passos:

<br>

### Defina qual Banco de Dados deseja Conectar:

<br>

> Para se Conectar ao Banco de Desenvolvimento, não altere o .env

#### Rode os comandos abaixo (Na fonte do Backend):

```
npm run DB
```
* Esse comando serve para, alem de gerar o schema e as migrations do prisma, reiniciar os dados do banco

<br>

> Para se Conectar ao Banco de Produção:
No arquivo .env, haverá quatro variaveis:
* Deploy_URL
* Deploy_Direct_URL
* Database_URL
* Direct_URL



Delete o Database_url e o Direct_url

Renomeie o Deploy_url para "DATABASE_URL" e o Deploy_direct_url para "DIRECT_URL"

<br>

### Como atualizar o Banco de Produção:

> Não use esse comando caso haja duvida, Apenas deve ser rodado quando houver um PR para a Main

```
npm run DB:Deploy
```


## Padrão de Migration:

1. Numero da Migration, em ordem crescente, sem repetição

2. Função que foi executada/ alterada

3. Tabela ou Schema que foi alterado 


### Exemplo: 003-alterTable-Alarmes

<br/>

