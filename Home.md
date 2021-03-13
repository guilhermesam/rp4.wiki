# Wiki - RP 4

- [Executando o projeto localmente](#executando-o-projeto-localmente)

## Executando o projeto localmente

- Clonando o repositório

`git clone https://github.com/guilhermesam/rp4`

- Caso não tenha o yarn instalado, instale-o com o comando:

`npm install --global yarn`

- Verificando a instalação:

`yarn --version`

- Instalando as dependências a partir do *package.json*:

`yarn install`

- Executando o script principal do projeto:

`yarn dev`

- Crie um local DB chamado `rp4`

- Migrando o DB para seu cliente local :

`yarn typeorm migration:run`



- O projeto possui o ESLint, uma ferramenta que garante que o código manterá um padrão de escrita. Para garantir a funcionalidade, pode ser necessário instalar uma extensão na IDE. No VSCode, a extensão chama-se "ESLint", do autor Dirk Baeumer. 

Caso aconteça o erro: Client does not support authentication protocol requested byort authentication protocol request b MySQL client',ed by server; consider upgrading MyclSQL client 

Execute a seguinte query no seu MySQLWorkbench :

`ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'macaco'`