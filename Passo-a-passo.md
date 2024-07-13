Mostrando como programar cada parte do sistema. 

# Criar um componente 

Este componente recebe dois parâmetros, um título e um componente filho. 

```javascript
export default function ComponentX({ title, children }) {
  return (
    <div>
      <h2> {title} </h2>
      <div>
        {children}
      </div>
    </div>
  )
}
```
# Criar uma nova página 
Escolher o local na ramificação de pastas dentro da pasta `app`. As pastas neste diretório servem de rotas para o sistema. Por exemplo, a pasta `app/admin/relatorio` implementa a rota `admin/relatorio`. O nome do arquivo JavaScript deve ser `page.tsx. 

# Menu lateral 

O código a seguir apresenta um exemplo de menu lateral com três botões laterais construídos com o componente `Link` do Next.js. O estilo e a animação de cada botão estão no arquivo CSS em `/app/page.module.css`.

```javascript
import Link from "next/link"
import styles from "../app/page.module.css"

export default function Navbar() {
  return (
    <div className={styles.menu}>
      <nav>
        <Link href="/admin/colaborador">Colaborador</Link>
        <Link href="/admin/projeto">Projeto</Link>
        <Link href="/admin/relatorio">Relatório</Link>
      </nav>
    </div>
  )
}
```

# Criar um layout 

O código a seguir está implementado em `app/admin/layout.tsx` e define layout com um menu lateral, um cabeçalho e uma página. Neste caso, as páginas que forem construídas no ramo da pasta `app/admin/` terão a estrutura deste layout. 

```javascript
import Header from "@/ui/header"
import Navbar from "@/ui/navbar"
import { Box } from "@mui/material"

export default function PagesLayout({
  children,
}: Readonly<{
  children: React.ReactNode
}>) {
  return (
    <div>
      <div>
        <Header />
      </div>
      <Box sx={{ flexDirection: "row", display: "flex" }}>
        <Navbar />
        {children}
      </Box>
    </div>
  )
}
```

# Começar o uso do Prisma 

Criar a estrutura inicial do Prisma:
```
npx prisma init
```

O comando acima cria o arquivo `schema.prisma` e outros. O código a seguir apresentar um exemplo de `schema.prisma` para configurar o banco de dados para `sqlite` e definir uma tabela no banco de dados (esquema) para usuários (`User`).

```prisma
datasource db {
  provider = "sqlite"
  url      = "file:./dev.db" 
}

model User { 
  id Int @default(autoincrement()) @id 
  name String 
  email String
}
```

Cria a estrutura de arquivo SQLs para a construção ou atualização do banco de dados. 
```
npx prisma migrate dev
```

Para acessar os banco de dados usando o Prisma _Studio_: 
```
npx prisma studio
```

Mais detalhes acessar o link [Manual Banco de Dados](https://github.com/orivaldosantana/mvp_banco_talentos/wiki/Banco-de-Dados). 

# Gravando no banco de dados 

O código a seguir obtêm os dados de um formulário contendo os campos nome e e-mail para gravar no banco de dados:
```javascript
'use server'
import { PrismaClient } from '@prisma/client'

export const addUser = async (formData: FormData) => {
  let name = formData.get('nome')
  let email = formData.get('email')

  const prisma = new PrismaClient()

  try {
    await prisma.user.create({
      data: {
        name: name.toString(),
        email: email.toString(),

      }
    })
  } catch (error) {
    console.error(error)
  } finally {
    await prisma.$disconnect()
  }
}
```

# Recuperando dados do banco de dados 

Criar um arquivo separado para organizar as funções relativas à recuperação dos dados no banco de dados. Sugestão para o caminho e nome do arquivo, `src/app/lib/data.ts`: 
```javascript
"use server";
import { PrismaClient } from "@prisma/client";

export const getUserData = async () => {
  const prisma = new PrismaClient();

  try {
    const users = await prisma.user.findMany();
    console.log(users);
    return users;
  } catch (error) {
    console.error(error);
  } finally {
    await prisma.$disconnect();
  }
};
```

Para mostrar os dados em uma página, podemos realizar uma chamada da função criada acima, `getUserData`, em uma página ou um componente do _frontend_, exemplo: 

```javascript
import { getUserData } from "@/app/lib/data";

export default async function RelatorioPage() {
  const users = await getUserData();

  return (
    <>
      {users !== undefined && (
        <div>
          {users.map((user) => (
            <div key={user.name}>{user.name}</div>
          ))}
        </div>
      )}
    </>
  );
}
```
 


