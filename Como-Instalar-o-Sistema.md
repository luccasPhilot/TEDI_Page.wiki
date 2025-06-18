# Como Instalar o Sistema Localmente

Siga este guia detalhado para instalar e configurar o **TEDI_Page** em sua máquina local.

-----

## Requisitos Essenciais

Antes de iniciar a instalação, certifique-se de ter os seguintes softwares instalados:

  * **Node.js**: Versão 16 ou superior.
  * **npm**: Gerenciador de pacotes do Node.js (geralmente vem com o Node.js).
  * **Angular CLI**: Versão 19 ou superior.
  * **PostgreSQL**: Configure uma instância com o banco de dados do projeto. Alternativamente, você pode usar o Docker Compose fornecido na pasta `./Backend` para subir o banco de dados.
  * **Docker** (opcional): Para executar a aplicação em contêineres.

-----

## Passos da Instalação

Comece clonando o repositório do projeto:

```bash
git clone https://github.com/luccasPhilot/TEDI_Page
```

-----

### Iniciando o Backend

1.  **Acesse o diretório do Backend**:

    ```bash
    cd TEDI_Page
    cd Backend
    ```

2.  **Instale as dependências**:

    ```bash
    npm install
    ```

3.  **Configure o arquivo `.env`**:
    Crie um arquivo `.env` na raiz do diretório `Backend` e preencha-o com as seguintes variáveis de ambiente, substituindo os valores pelos detalhes da sua configuração:

    ```
    PORT=<PortaDaAplicacao>

    SECRET=<ChaveSecretaJWT>
    TOKEN_EXPIRATION=<TempoDeExpiracaoDoTokenEmMilisegundos>

    FRONTEND_URL=<URLDoFrontend>

    EMAIL_USER=<UsuarioDoEmail>
    EMAIL_PASS=<SenhaDoEmail>

    DB_NAME=<NomeDoBancoDeDados>
    DB_USER=<UsuarioDoBancoDeDados>
    DB_PASS=<SenhaDoBancoDeDados>
    DB_HOST=<HostDoBancoDeDados>
    DB_PORT=<PortaDoBancoDeDados>
    ```

> [!NOTE]
> Para obter o `EMAIL_USER` e `EMAIL_PASS` (senha de aplicativo do Gmail), consulte a documentação detalhada: [Configurando o Gmail para envio de e-mails](https://dev.to/matheusgondra/envio-de-email-com-nodejs-e-gmail-520d#configurando-o-gmail).
>
> O `FRONTEND_URL` deve ser a URL onde seu frontend estará rodando, por exemplo: `http://localhost:4200`.

4.  **Inicialize o Banco de Dados**
- Importe o script SQL de estrutura do banco de dados, que está localizado na pasta `/Documentacao - TEDI/Database/DB structure.sql`, para sua instância do PostgreSQL.

- Na mesma pasta tem um arquivo `Initial Inserts.sql` rode-o para ter alguns dados nas tabelas.

> [!NOTE]
> É inserido um user padrão para fazer login no frontend em `/login`
>
> Usuário: admin@example.com
>
> Senha: 1234

5.  **Execute o Projeto Backend**:

    ```bash
    npm start
    ```

-----

### Iniciando o Frontend

1.  **Acesse o diretório do Frontend**:

    ```bash
    cd TEDI_Page
    cd Frontend
    ```

2.  **Instale as dependências**:

    ```bash
    npm install
    ```

3.  **Variável de Ambiente do Frontend**:
    Na pasta `./src/environments`, localize o arquivo de ambiente (por exemplo, `environment.ts` ou `environment.development.ts`) e defina a URL base para o backend. Por exemplo, se o backend estiver rodando na porta `3333` em sua máquina local, defina `http://localhost:3333`.

4.  **Execute o Projeto Frontend**:

    ```bash
    npm start
    ```

5. Agora é possivel acessar a aplicação

- lembrando que em `/login` você entra nas telas de administração