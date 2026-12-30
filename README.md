# DicoFood

Cardápio virtual e pedidos online para restaurantes. Projeto do meu Trabalho de Conclusão de Curso (TCC), feito em 2022.

Este repositório é o **site**, em Vue.js. A API foi feita à parte, em .NET com SQL Server.

## O que tem
- Cardápio para o cliente escolher e pedir
- Cadastro, login e perfil do usuário
- Cadastro, edição e lista de produtos
- Relatório de vendas

## Feito com
Vue 2, Vue Router, Vuetify, Bootstrap e Axios.

## Rodar no computador
Precisa do Node.js e da API no ar. O endereço da API fica em `src/plugins/axios.js`.

```sh
npm install
npm run serve
```

Se o Node 17 ou mais novo mostrar o erro `ERR_OSSL_EVP_UNSUPPORTED`, use o Node 16.

> Projeto de estudo, encerrado. Fica aqui como registro.
