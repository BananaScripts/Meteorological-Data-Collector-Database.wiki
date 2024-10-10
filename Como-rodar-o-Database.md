<br>

# Em caso de Alteração do Banco:


***
#### AVISO: O firewall da Fatec impede a conexão com o Banco de dados na WEB
***


### 1. Rode os comandos abaixo (Dentro da pasta ./Src ):

```
npm install prisma --save-dev

npm install @prisma/client

npm run start
```


### 2. Defina a Migration feita no Banco de Dados:

Se todas as funções foram executadas corretamente, o terminal deve responder com 2 perguntas:

1.  We need to reset the "public" schema at "aws-0-sa-east-1.pooler.supabase.com:5432"       
Do you want to continue?

Digite "y", para permitir que as alterações sejam feitas

2. Enter a name for the new migration: 

Digite o nome da Migration, de acordo com o padrão abaixo


## Padrão de Migration:

1. Numero da Migration, em ordem crescente, sem repetição

2. Função que foi executada/ alterada

3. Tabela ou Schema que foi alterado 


### Exemplo: 003-alterTable-Alarmes

<br/>

