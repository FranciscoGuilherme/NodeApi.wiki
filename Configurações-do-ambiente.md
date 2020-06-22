<h1 align="center">Configurações do ambiente</h1>

* [Configuração inicial do ambiente](#configuracao-inicial-do-ambiente)
    * [Instalação das dependências](#instalacao-das-dependencias)
    * [Variáveis de ambiente](#variaveis-de-ambiente)
    * [Camada de persistência](#camada-de-persistencia)
    * [Execução](#execucao)

<br />

## Configuração inicial do ambiente

### Instalação das dependências
- Após o clone do projeto execute o comando:
    - ```shell
        $ npm install
      ```

### Variáveis de ambiente
- Foram configurados scripts de apoio ao desenvolvimento.
    - __start__: iniciar a aplciação com o comando node.
    - __dev__: iniciar a aplicação assistida pelo nodemon.
    - __test__: iniciar a aplicação assistida com jest.
- Para a execução do comando de desenvolvimento siga os passos abaixo.
    - Dentro do diretório da aplicação __src__/ crie o arquivo __dev.env__ com base no __sample.dev.env__ e configure as variáveis.
    - | Variável              | Descrição                                                    |
        | :-------------------- | :----------------------------------------------------------- |
        | PORT                  | Porta para escuta pelo servidor Node.js                      |
        | JWT_SECRET            | Conjunto de caracteres utilizados para criação do token de autenticação |
        | AWS_REGION_NAME       | Região do bucket do S3                                       |
        | AWS_BUCKET_NAME       | Nome do bucket de armazenamento de arquivos                  |
        | AWS_ACCESS_KEY_ID     | Chave de acesso, do usuário, o bucket                        |
        | AWS_SECRET_ACCESS_KEY | Chave de acesso secreta, do usuário, o bucket                |
        | MONGO_DB              | URL de conexão com o banco de dados MongoDB                  |
- O procedimento é similar para o uso do script de testes.
    - Dentro do diretório da aplicação __src__/ crie o arquivo __test.env__ com base no __sample.test.env__ e configure as variáveis.

### Camada de persistência
- Para comunicação com o bando de dados existem duas alternativas para o desenvolvimento local.
    - Criação de um conteiner com a imagem do mongo.
    - Criação de um cluster com o mongo no site: https://cloud.mongodb.com/.

### Execução
- Após as configurações, basta apenas executar um dos comandos:
    - ```shell
        $ npm start
      ```
    - ```shell
        $ npm run dev
      ```
    - ```shell
        $ npm run test
      ```