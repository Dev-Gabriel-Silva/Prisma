# Prisma ORM

Este repositório é um estudo sobre o Prisma ORM. Escolhi esse ORM por considerá-lo uma boa opção para meu projeto. A decisão foi baseada nos principais benefícios destacados pela documentação oficial:

- Tipagem segura com excelente experiência de desenvolvimento (DX);
- Schema declarativo;
- Migrações, consultas e modelagem de dados integradas em uma única ferramenta.

# Configuração do Projeto

## 1. Criar um novo projeto

```bash
mkdir hello-prisma
cd hello-prisma
```

### 1.1 Inicializar o TypeScript no projeto

```bash
npm init -y
npm install typescript tsx @types/node --save-dev
npx tsc --init
```

---

## 2. Instalar as dependências

```bash
npm install prisma @types/pg --save-dev
npm install @prisma/client @prisma/adapter-pg pg dotenv
```

### Função de cada pacote

- `prisma` — Interface de linha de comando (CLI) do Prisma utilizada para executar comandos como `prisma init`, `prisma migrate` e `prisma generate`.

- `@prisma/client` — Cliente Prisma utilizado para realizar consultas no banco de dados.

- `@prisma/adapter-pg` — Adaptador do driver `node-postgres`, responsável por conectar o Prisma Client ao PostgreSQL.

- `pg` — Driver PostgreSQL para Node.js.

- `@types/pg` — Definições de tipos TypeScript para o pacote `pg`.

- `dotenv` — Carrega variáveis de ambiente a partir do arquivo `.env`.

---

## 3. Configurar suporte a ESM

### `tsconfig.json`

```json
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "bundler",
    "target": "ES2023",
    "strict": true,
    "esModuleInterop": true,
    "ignoreDeprecations": "6.0"
  }
}
```

O arquivo `package.json` também deve estar configurado corretamente:

```json
{
  "type": "module"
}
```

---

## 4. Inicializar o Prisma ORM

Agora podemos executar a CLI do Prisma:

```bash
npx prisma
```

Em seguida, inicializamos o projeto Prisma criando o arquivo de schema:

```bash
npx prisma init --datasource-provider postgresql --output ../generated/prisma
```

Esse comando realiza as seguintes tarefas:

- Cria o diretório `prisma/` com o arquivo `schema.prisma`, responsável pela configuração da conexão com o banco de dados e definição dos modelos;

- Cria o arquivo `.env` na raiz do projeto para armazenar variáveis de ambiente;

- Cria o arquivo `prisma.config.ts` com as configurações do Prisma.

O arquivo `prisma.config.ts` gerado possui a seguinte estrutura:

```ts
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: {
    path: "prisma/migrations",
  },
  datasource: {
    url: env("DATABASE_URL"),
  },
});
```

O schema utiliza o gerador `prisma-client` no formato ESM e salva os arquivos em um diretório personalizado:

```prisma
generator client {
  provider = "prisma-client"
  output   = "../generated/prisma"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

Atualize o arquivo `.env` com a URL de conexão do banco de dados:

```env
DATABASE_URL="postgresql://username:password@localhost:5432/mydb?schema=public"
```

Substitua os valores de exemplo pelas credenciais reais:

- `username` — Nome de usuário do PostgreSQL;
- `password` — Senha do PostgreSQL;
- `localhost:5432` — Host e porta do banco;
- `mydb` — Nome do banco de dados.

---

## 5. Definir a modelagem de dados

Abra o arquivo `prisma/schema.prisma` e adicione os seguintes modelos:

```prisma
model User {
  id    Int    @id @default(autoincrement())
  email String @unique
  name  String?

  posts Post[]
}

model Post {
  id        Int     @id @default(autoincrement())
  title     String
  content   String?
  published Boolean @default(false)

  author   User @relation(fields: [authorId], references: [id])
  authorId Int
}
```

---

## 6. Criar e aplicar a primeira migração

Execute o comando abaixo para criar a primeira migração:

```bash
npx prisma migrate dev --name init
```

Esse comando cria as tabelas no banco de dados com base no schema definido.

Em seguida, gere o Prisma Client:

```bash
npx prisma generate
```

---

## 7. Instanciar o Prisma Client

Agora podemos criar uma instância do Prisma Client utilizando o adaptador PostgreSQL:

```ts
import "dotenv/config";
import pg from "pg";

import { PrismaPg } from "@prisma/adapter-pg";
import { PrismaClient } from "../generated/prisma/client";

const connectionString = process.env.DATABASE_URL!;

const pool = new pg.Pool({
  connectionString,
});

const adapter = new PrismaPg(pool);

const prisma = new PrismaClient({
  adapter,
});

export { prisma };
```

---

## 8. Executar a primeira consulta

Crie o arquivo `script.ts` para testar a configuração:

```ts
import { prisma } from "./lib/prisma";

async function main() {
  // Cria um novo usuário com um post relacionado
  const user = await prisma.user.create({
    data: {
      name: "Alice",
      email: "alice@prisma.io",
      posts: {
        create: {
          title: "Hello World",
          content: "This is my first post!",
          published: true,
        },
      },
    },
    include: {
      posts: true,
    },
  });

  console.log("Created user:", user);

  // Busca todos os usuários e seus respectivos posts
  const allUsers = await prisma.user.findMany({
    include: {
      posts: true,
    },
  });

  console.log("All users:", JSON.stringify(allUsers, null, 2));
}

main()
  .then(async () => {
    await prisma.$disconnect();
  })
  .catch(async (e) => {
    console.error(e);
    await prisma.$disconnect();
    process.exit(1);
  });
```

Execute o script:

```bash
npx tsx script.ts
```

O terminal deverá exibir o usuário criado e todos os usuários cadastrados no banco de dados.

---

## 9. Explorar os dados com o Prisma Studio

O Prisma Studio é uma interface visual para gerenciamento dos dados do banco.

Inicie-o com o comando:

```bash
npx prisma studio
```
