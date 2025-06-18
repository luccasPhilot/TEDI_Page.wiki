Este documento descreve como o projeto TEDI_Page é implantado em ambiente de produção.

## Pré-requisitos

- Docker instalado
- Acesso ao repositório do projeto (GitHub)

## Passos para Deploy

1. Clone o repositório do projeto:
   ```bash
   git clone https://github.com/luccasPhilot/TEDI_Page

2.  **Acesse o diretório do Docker Compose**:

    ```bash
    cd TEDI_Page
    cd Deploy
    ```
3. Crie as secrets necessárias

Passos
- Crie um .env com as mesmas envs do Backend [Como Instalar o Sistema](Como-Instalar-o-Sistema) passo 4
- Rode o script `convert-env-to-secrets.js`
    ```bash
    node convert-env-to-secrets.js
    ```

4. Rode o docker compose
    ```bash
    docker compose up -d --build
    ```

## Atualizações
Para atualizar o sistema, basta puxar as últimas mudanças do repositório e repetir o processo.