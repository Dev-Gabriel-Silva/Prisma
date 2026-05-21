# Prisma ORM

Esse é um estudo sobre o Prisma ORM. Escolhi esse ORM baseado em ser bom para meu projeto, considerei os pontos positivos que são listados na documentação oficial:

- Valor de tipo seguro e com boa experiência de desenvolvimento.
- Declarative schema
- Migrations, querying e modelagem da dados em um só kit.

# Configurações

1. Criar um novo projeto

```Bash
 mkdir hello-prisma
 cd hello-prisma
```
1.1. Iniciar o TypeScript no projeto

```Bash
 npm init
 npm install typescript tsx @types/node --save-dev
 npx tsc --init
```

2. Instalar dependências

```Bash
 npm install prisma @types/pg --save-dev
 npm install @prisma/client @prisma/adapter-pg pg dotenv
```
#### o que cada pacote faz:

- prisma - A interface de linha de comando para rodar os comandos de CLI do prisma como prisma init, prisma migrate e prisma generate.

- @prisma/client - A biblioteca do cliente prisma para pesquisar nosso banco de dados.

- @prisma/adapter-pg - O adaptador de driver node-postgres que conecta o Prisma Cliente no nosso banco de dados

- pg - O driver de banco de dados node-postgres

- @types/pg - Definições de tipos TypeScript para node-postgres

- dotenv - Carrega as váriaveis de ambiente do seu arquivo .env

3. Configurar o suporte ESM

#### tsconfig.json

```TypeScript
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

O package.json também deve estar devidamente configurado:

```
 {
  "type": "module" 
 }
```

4. Iniciar o prisma ORM

Agora podemos invocar o CLI do prisma com o npx:

```Bash
 npx prisma
```

Em seguida configuramos nosso projeto Prisma criando o arquivo de Schema com o seguinte comando:

```Bash
 npx prisma init --datasource-provider postgresql --output ../generated/prisma
```

Esse comando realiza algumas tarefas:

- Cria um prisma/ diretório com um arquivo schema.prisma contento a conexão com o banco de dados e modelos de schema.

- Cria um .env arquivo no diretório raiz para váriaveis de ambiente

- cria um prisma.config.ts arquivo para configuração do Prisma

O arquivo gerado prisma.config.ts tem o seguinte aspecto:

```TypeScript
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

O schema usa o gerador prisma-client no formato ESM e salva os arquivos em uma pasta personalizada:

```TypeScript
 generator client {
    provider = "prisma-client"
    output = "../generated/prisma"
 }

 datasource db {
    provider = "postgresql"
 }
```

Atualizamos o arquivo .env com a URL de conexão do nosso banco de dados:

```dotenv
 DATABASE_URL="postgresql://username:password@localhost:5432/mydb?schema=public"
```

Substitua os espaços reservados pelas suas credenciais reais do banco de dados:

- username: Seu nome de usuário do postgre
- password: Sua senha do postgre
- localhost:5432: seu host e porta do postres
- mydb: Nome do seu banco de dados

5. Definir a modelagem de dados

Abra o prisma/schema.prisma e adicione os seguintes modelos para exemplo:

```TypeScript
 model User {
    id Int @id @default(autoincrement())
    email String @unique
    name String?
    posts Post[]
 }

 model Post {
    id Int @id @default(autoincrement())
    title String
    content String?
    published Boolean @default(false)
    author User @relation(fields: [authorId], references: [id])
    authorId Int
 }
```


6. Criar e aplicar a primeira migração

Criar a primeira migração para configurar as tabelas de banco de dados:

```TypeScript
 npx prisma migrate dev --name init
``` 

Este comando cria as tabelas do banco de dados com base no schema.

Agora executamos o seguinte comando para gerar o cliente Prisma:

```Bash
 npx prisma generate
```

7. Instanciar o cliente Prisma

Agora que instalamos todas as dependências, podemos instanciar o cliente Prisma. Você precisa passar uma instância do adaptador do driver do prisma ORM para o cliente: 

```TypeScript
 import "dotenv/config";
 import { PrismaPg } from "@prisma/adapter-pg";
 import { PrismaClient } from "../generated/prisma/client";

 const connectionString = `${process.env.DATABASE_URL}`;

 const adapter = new PrismaPg({ connectionString });
 const prisma = new PrismaClient({ adapter });

 export { prisma };
```

8. Escreva nossa primeira consulta

Criar um script.ts para testar a nossa configuração:

```TypeScript
 import { prisma } from "./lib/prisma";

 async function main() {
    // Cria um novo usuário com um post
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
        }
    });

    console.log("Created user: ", user);

    // Faz um fetch para todos os usuários e seus posts

    const allUsers = await prisma.user.findMany({
        include: {
            posts: true,
        }
    });
    console.log("All users: ", JSON.stringigy(allUsers, null, 2));
};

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

Executamos o script:

```Bash
 npx tsx script.ts
```

Devemos ver o usuário criado e todos os usuários impressos no console!

9. Explorar os dados usando o Prisma Studio

O Prisma Studio é um editor visual para seu banco de dados. Iniciamos com:

```Bash
 npx prisma studio
```
