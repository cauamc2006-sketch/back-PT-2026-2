# STOCK.IO — Backend

API REST da STOCK.IO, projeto do **Grupo 1 da CJR**. A plataforma reúne lojas e seus catálogos em um só lugar para que visitantes descubram produtos por categoria, consultem perfis de lojas e leiam comentários e avaliações. O backend fornece esses dados ao frontend e gerencia contas, autenticação e imagens do catálogo.

## Colaboradores

- Caua Mendes Coelho (`cauamc2006-sketch`)
- Igor Dantas Araújo (`IgorDARAUJO`)
- Lucas Nunes (`lucastnunes06`)
- Matheus Moretti Soares (`Boynic3`)

## Tecnologias

- **NestJS e TypeScript** para a API e a validação de requisições.
- **PostgreSQL e Prisma** para persistência, modelagem e migrações.
- **JWT, Passport e bcrypt** para autenticação e armazenamento de hashes de senha.
- **Jest e Supertest** para testes automatizados.

## Como rodar localmente

### 1. Preparar o ambiente

Tenha Node.js 24.15 ou superior dentro da série 24, npm (incluído com o Node.js) e uma instância do PostgreSQL em execução. Crie no PostgreSQL um banco vazio chamado `stockio` e use uma conta com permissão para executar as migrações nesse banco.

Se ainda não tiver o repositório, clone-o e entre na pasta do backend.

```bash
git clone https://github.com/cauamc2006-sketch/back-PT-2026-2.git
cd back-PT-2026-2
```

### 2. Configurar a conexão

Na raiz do backend, crie um arquivo `.env` com a URL do banco. Substitua `usuario`, `senha`, o host e a porta pelos dados da sua instância. Mantenha o arquivo local, pois ele contém credenciais.

```dotenv
DATABASE_URL="postgresql://usuario:senha@localhost:5432/stockio?schema=public"
```

### 3. Instalar dependências e aplicar as migrações

Execute os comandos abaixo na raiz do backend.

```bash
npm ci
npx prisma generate
npx prisma migrate deploy
```

O primeiro comando instala as versões registradas no arquivo de dependências, o segundo gera o cliente Prisma e o terceiro aplica as migrações existentes ao banco configurado.

### 4. Popular o banco com dados de exemplo 

```bash
npm run seed
```

O seed insere dados de demonstração, incluindo categorias, lojas e produtos. As contas do seed usam hashes fictícios. Para testar o login, cadastre sua própria conta pela API.

### 5. Iniciar e verificar a API

```bash
npm run start:dev
```

A API fica disponível em `http://localhost:3001` e o modo de desenvolvimento reinicia o servidor ao detectar alterações. Em outro terminal, verifique se ela responde.

```bash
curl http://localhost:3001/
curl http://localhost:3001/categorias
```

A primeira requisição retorna `Hello World!`. A segunda consulta o PostgreSQL e retorna a lista de categorias, que fica vazia em um banco novo até que haja categorias cadastradas ou que o seed seja executado. Para trocar a porta, inicie com `PORT=3002 npm run start:dev` em um terminal Bash ou Zsh.

Se estiver rodando o frontend em paralelo, ele usa `http://localhost:3001` por padrão. Para usar outro endereço, configure `NEXT_PUBLIC_API_URL` no ambiente do frontend e reinicie-o.

## Principais rotas

| Rota | O que oferece |
| --- | --- |
| `POST /user` | Cadastro de usuário. |
| `POST /auth/login` | Login com e-mail e senha. Retorna o token JWT e o ID do usuário. |
| `GET /user/me/profile` | Consulta do perfil autenticado. |
| `GET /loja` e `GET /loja/:id` | Listagem de lojas e detalhes de uma loja. |
| `GET /produto` e `GET /produto/:id` | Listagem e detalhes de produtos. |
| `GET /produto/:id/imagens` | Consulta das imagens de um produto. |
| `GET /categorias` | Listagem de categorias. Use `?raiz=true` para categorias de nível superior ou `?categoriaPaiId=1` para subcategorias de um ID. |
| `GET /comentarios` | Listagem de comentários. |
| `GET /avaliacao-loja` e `GET /avaliacao-produto` | Consulta de avaliações de lojas e produtos. |

As rotas protegidas esperam o cabeçalho `Authorization: Bearer <token>`. Os endpoints de upload `POST /loja/upload` e `POST /produto/upload` recebem arquivos via `multipart/form-data`. A aplicação armazena os arquivos em `uploads/` e os serve pelo caminho `/uploads/`.

### Exemplo de cadastro e login

```bash
curl -X POST http://localhost:3001/user \
  -H 'Content-Type: application/json' \
  -d '{"username":"demo_local","name":"Conta Demo","email":"demo@example.com","senha":"senha-demo-2026"}'

curl -X POST http://localhost:3001/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"demo@example.com","senha":"senha-demo-2026"}'
```

## Estrutura do backend

- `src/` reúne os módulos NestJS, com controllers para as rotas, serviços para as regras da aplicação e DTOs para os dados de entrada.
- `prisma/` contém o esquema do banco, o histórico de migrações e o script de seed.
- `test/` contém a configuração e os testes de ponta a ponta. Os testes unitários ficam ao lado dos módulos em `src/`.
- [docs/modelagem.md](docs/modelagem.md) descreve a modelagem do banco.
- [testes_insomnia/Insomnia.md](testes_insomnia/Insomnia.md) reúne material para testar os endpoints manualmente.

## Comandos de desenvolvimento

| Comando | Finalidade |
| --- | --- |
| `npm run build` | Compila o backend para `dist/`. |
| `npm run start:prod` | Executa o backend compilado após o build. |
| `npm test` | Executa a suíte padrão do Jest. |
| `npm run test:e2e` | Executa os testes de ponta a ponta. |
| `npm run lint` | Analisa o código com Oxlint. |
