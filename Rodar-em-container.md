## Pré-requisitos

Certifique-se de que os seguintes requisitos estão instalados e configurados em seu servidor de produção:

  * **Docker**: A plataforma Docker deve estar instalada e em execução.
  * **Acesso ao Repositório**: Você precisa ter acesso de clone ao repositório do projeto no GitHub.

-----

## Passos para Implantação (Deploy)

Siga estas etapas para colocar o TEDI\_Page em produção:

1.  **Clone o Repositório do Projeto**:
    Comece clonando o repositório principal em seu servidor:

    ```bash
    git clone https://github.com/luccasPhilot/TEDI_Page
    ```

2.  **Acesse o Diretório de Deploy do Docker**:
    Navegue até a pasta que contém os arquivos de configuração do Docker Compose:

    ```bash
    cd TEDI_Page/Deploy
    ```

3.  **Configure e Crie as Docker Secrets**:
    Para garantir a segurança das variáveis de ambiente, o projeto utiliza Docker Secrets.

      * **Crie o arquivo `.env`**: Na raiz do diretório `Deploy`, crie um arquivo `.env` com todas as variáveis de ambiente necessárias para o Backend, conforme a seção [Como Instalar o Sistema](Como-Instalar-o-Sistema) - Passo 4 (Backend).

      * **Gere a senha do usuário inicial**:
        Altere o arquivo `./postgresql/02_load_data.sql` para definir o e-mail e a senha do usuário administrador inicial. Para gerar o hash da senha, utilize o script `gerar-hash.js` localizado na mesma pasta `Deploy`.

        1.  Abra o arquivo `gerar-hash.js` e insira a senha desejada na variável `senha`.
           
        2.  Execute o script para gerar o hash:
            ```bash
            node gerar-hash.js
            ```
        3.  Copie o hash gerado e cole-o no `02_load_data.sql`, substituindo o valor existente:
            ```sql
            INSERT INTO users (id, name, email, password) VALUES (1, 'Tedi Root User', 'seu_email@example.com', 'SEU_HASH_GERADO_AQUI');
            ```

      * **Converta `.env` para Secrets**:
        Execute o script `convert-env-to-secrets.js` para criar os arquivos de secrets a partir do seu `.env`. Este script irá gerar a pasta `.secrets/` com um arquivo para cada variável.

        ```bash
        node convert-env-to-secrets.js
        ```

4.  **Execute o Docker Compose**:
    Com as secrets configuradas, inicie os serviços da aplicação (Backend, PostgreSQL e Frontend) e construa as imagens:

    ```bash
    docker compose up -d --build
    ```

    Isso iniciará todos os contêineres e o TEDI\_Page estará acessível na porta configurada para o frontend (padrão 8080).

-----

## Atualizações do Sistema

Para atualizar o TEDI\_Page com as últimas modificações do repositório:

1.  **Acesse o diretório do projeto**:
    ```bash
    cd TEDI_Page
    ```
2.  **Puxe as últimas alterações**:
    ```bash
    git pull origin main # ou a branch que você usa para produção
    ```
3.  **Reconstrua e reinicie os serviços**:
    Volte ao diretório `Deploy` e execute o comando `docker compose up` com a flag `--build` para garantir que as novas imagens sejam construídas e os contêineres reiniciados:
    ```bash
    cd Deploy
    docker compose up -d --build
    ```

-----