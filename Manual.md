
# Rotas no Next.js 

No Next.js, o roteamento é baseado no sistema de arquivos, o que significa que as rotas são definidas com base na estrutura de diretórios e arquivos em seu projeto.

Resumo do funcionamento de rotas:

1. Todas as páginas são armazenadas na pasta dentro de da pasta `app/`. Cada arquivo `.js`, `.jsx`, `.ts`, ou `.tsx` nesta pasta corresponde a uma rota na sua aplicação.

2. O arquivo `pages.js` corresponde à rota raiz (`/`) da aplicação.

3. Outros arquivos na pasta `app` correspondem a rotas com o mesmo nome do arquivo. Por exemplo, `about.js` corresponderia à rota `/about`.

4. Se você criar uma pasta dentro de `app`, ela representará um segmento de rota. Por exemplo, se você tiver um arquivo em `admin/collaborator.js`, ele corresponderá à rota `/admin/collaborator`.

5. O Next.js também suporta rotas dinâmicas. Por exemplo, `/admin/collaborator/[id].js` corresponderia a qualquer rota na forma de `/admin/collaborator/1`, `/admin/collaborator/2`, etc., onde `1`, `2` são parâmetros dinâmicos acessíveis no componente de página.

# Layout no Next.js 

No Next.js, um layout de página é um componente que pode ser usado para envolver várias páginas e fornecer um layout comum a todas elas. Isso é útil para componentes que devem aparecer em todas as páginas, como cabeçalhos, rodapés, barras de navegação, etc.

No arquivo `admin/layout.js`, `PagesLayout` é um componente de layout. Ele recebe `children` como propriedade, que representa o conteúdo específico da página que está sendo renderizada.

O componente `PagesLayout` funciona da seguinte maneira:

1. Ele importa componentes de UI (`NavBar` e `Header`).

2. O componente `PagesLayout` retorna uma estrutura HTML que inclui o `Header` e o `NavBar`, bem como um espaço para o conteúdo da página (`children`).

Para aplicar um layout em páginas no Next.js 14, basta criar um arquivo `layout.js` na pasta da página desejada que os arquivos e subpastas, na mesma pasta do arquivo `layout.js`, serão afetados. Para mais informações [acesse aqui](https://nextjs.org/docs/app/building-your-application/routing/layouts-and-templates). 

# Design 

## Material UI 
A biblioteca adota neste projeto para a construção de componentes do frontend é a [Material UI](https://mui.com/), uma biblioteca popular de componentes de interface do usuário para React. Ela implementa o design do Material Design do Google, fornecendo uma variedade de componentes pré-construídos que seguem essas diretrizes de design. Os componentes do Material-UI incluem botões, cartões, diálogos, formulários, ícones, menus, barras de navegação, e muito mais. Cada componente é altamente personalizável e pode ser estilizado para se adequar à aparência e ao comportamento desejados.

Exemplo de uso de um componente para agrupar outros componentes e aplicar estilos a eles, `Box`:
```javascript
      <Box
        sx={{
          display: 'flex',
          justifyContent: 'center',
          alignItems: 'center',
          flexDirection: 'column'
        }}
      >
        <Typography variant="h4" sx={{ color: '#3030a1', margin: 5 }}>
          {title}
        </Typography>
        ...
      </Box>
```
A propriedade `sx` é utilizada para aplicar estilos específicos diretamente ao componente.

# Banco de Dados 

## Prisma 
Primsa é um ORM (Object-Relational Mapping) de código aberto (https://www.prisma.io/). ORM significa _Object-Relational Mapping_ (Mapeamento Objeto-Relacional), é uma técnica de programação que converte dados entre sistemas incompatíveis usando programação orientada a objetos. No contexto de bancos de dados, um ORM é uma camada de software que ajuda a converter dados entre o banco de dados (que geralmente é relacional) e o modelo de objeto da linguagem de programação.

Um ORM permite que o programador interaja com banco de dados, como se estivesse trabalhando com objetos JavaScript. Ele abstrai e encapsula as complexidades de operações SQL, permitindo que os desenvolvedores manipulem os dados do banco de dados sem precisar escrever consultas SQL complexas. Além disso, os ORMs fornecem uma série de outros recursos úteis, como rastreamento de alterações, e gerenciamento de migrações de banco de dados.

Para começar a usar o Prisma no projeto execute o seguinte comando: 
```
npx prisma init
```
Este comando inicializa um novo projeto Prisma no diretório atual (raiz do projeto). Ele cria um novo arquivo `prisma/.env` para as variáveis de ambiente e um arquivo `prisma/schema.prisma` que define o esquema do banco de dados.

Note que `npx` é usado em vez de `npm` porque `npx` é uma ferramenta que vem com npm e permite executar pacotes npm que foram instalados globalmente. `prisma init` é um comando do CLI do Prisma, então ele precisa ser executado com `npx` se você estiver usando npm.

## Esquema 

Um esquema de banco de dados é uma representação do seu layout e sua estrutura. Ele define as tabelas, campos, relações entre tabelas e outras propriedades do banco de dados.

No Prisma, o esquema do banco de dados é definido no arquivo `schema.prisma`. Este arquivo contém as seguintes partes principais:

1. `generator client`: Esta seção define a configuração do cliente Prisma. O `provider` é definido como `prisma-client-js`, o que significa que o Prisma gerará um cliente em JavaScript para você.

1. `datasource`: Esta seção define a configuração do banco de dados, incluindo o tipo de banco de dados (por exemplo, PostgreSQL, MySQL, SQLite) e a URL do banco de dados. Uma opção de banco de dados `postgresql` em núvem e fácil utilização é o https://neon.tech/. A Neon fornece uma conta de banco de dados gratuitamente que é suficiente para uma implementação inicial. 

1. `model`: Cada modelo representa uma tabela no banco de dados. Os campos do modelo representam colunas na tabela. Os decoradores (por exemplo, `@id`, `@default`, `@unique`) são usados para definir características adicionais para as colunas.

Após a configuração do esquema, o comando `prisma generate` é executado para gerar o cliente Prisma para fornecer um meio de interação com o banco de dados.


### Modelo de Dados para Usuários

O um modelo `User` representa uma tabela `User` no banco de dados. Cada campo no modelo representa uma coluna na tabela. Os decoradores como `@id`, `@default`, `@unique` e `@updatedAt` são usados para definir características adicionais para as colunas.
 
A linha `id String @id @default(cuid())` define uma coluna chamada `id` na tabela do banco de dados. Detalhadamente: 
- `id`: Este é o nome da coluna.
- `String`: Este é o tipo de dados da coluna. Neste caso, a coluna `id` armazenará strings.
- `@id`: Este é um decorador Prisma que indica que a coluna `id` é a chave primária da tabela. Cada tabela deve ter exatamente uma coluna com o decorador `@id`.
- `@default(cuid())`: Este é outro decorador Prisma que define um valor padrão para a coluna quando uma nova linha é criada. `cuid()` é uma função que gera uma string única, o que é útil para IDs. 

A linha `name String?` define uma coluna chamada `name` do tipo `String` na tabela do banco de dados. O operador `?` é opcional. Isso significa que a coluna `name` pode conter um valor `null`.  

## Migração 

Uma migração de banco de dados é uma alteração ou conjunto de alterações feitas na estrutura do banco de dados. As migrações são usadas para adicionar, alterar ou remover tabelas, colunas, índices e outros aspectos do esquema do banco de dados. As migrações são definidas em arquivos de migração, que são _scripts_ que descrevem as alterações a serem feitas no banco de dados. Cada arquivo de migração corresponde a uma versão específica do esquema do banco de dados.

O _Prisma Migrate_ é a ferramenta de migração de banco de dados do Prisma. Ele permite que você defina migrações em seu arquivo `schema.prisma` e as aplique ao seu banco de dados usando comandos como `npx prisma migrate dev` (para ambiente de desenvolvimento) e `prisma migrate deploy` (para ambiente de produção).

Explicação detalhada sobre o comando `npx prisma migrate dev`: 

1. Ele verifica se há alguma mudança no arquivo `schema.prisma` que ainda não foi aplicada ao banco de dados.

2. Se houver alguma mudança, ele cria uma nova migração para essas mudanças. 

3. Ele aplica a nova migração ao banco de dados. Isso atualiza a estrutura do banco de dados para corresponder ao que está definido no arquivo `schema.prisma`.

4. Ele gera o _Prisma Client_ com base no esquema atualizado. O _Prisma Client_ é uma biblioteca que permite que seu código interaja com o banco de dados.

Portanto, `npx prisma migrate dev` é uma maneira conveniente de atualizar o banco de dados e o _Prisma Client_ sempre que você faz uma mudança no  esquema de banco de dados.

## Prisma _Studio_ 

Prisma Studio é uma interface gráfica do usuário (GUI) auto-hospedada para visualizar e editar dados em seu banco de dados. É uma alternativa moderna para as tradicionais interfaces de administração de banco de dados. Prisma Studio fornece uma visão intuitiva dos dados e permite execução de operações CRUD (_Create, Read, Update, Delete_) diretamente na interface. Ele também fornece recursos para filtrar e ordenar dados, visualizar registros relacionados e muito mais.

Para iniciar o Prisma _Studio_, use o comando: 
```bash
npx prisma studio
```
Este comando abrirá o Prisma _Studio_ no navegador padrão.

# Gravando Dados de Formulário
Esta seção apresenta uma sugestão, _Server Actions_, para enviar os dados de formulário para o servidor para serem armazenados em um banco de dados. 

# _Server Actions_ 

O conceito de ações de servidor (_server actions_) foi implementado na versão 14 do Next.js e facilita muito o envio de dados para o _backend_.  _Server Actions_ são funções assíncronas executadas do lado servidor, para mais informações [clique aqui](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations). 

Exemplo a seguir mostra um código de uma página muito simples, apenas com uma caixa de texto e um botão. O código ficou salvo no arquivo `app/server_action_test`:

```javascript
import {addTest} from "../lib/action"

const ServerActionTestPage = () => {
  return (
    <div>
      <form action={addTest}> 
      <input type="text" name="name" placeholder="Your name" />
      <button>Create</button>
      </form>
    </div>
  )
}

export default ServerActionTestPage
```

No Next.js 14 o atríbuto `action` do formulário html tem um papel de permitir acesso aos dados do formulário e enviá-los para a função associada a este atributo. No exemplo acima é a função `addTest`. O código abaixo, do arquivo `app\lib\action.ts`, implementa a função `addTest`: 

```javascript
export const addTest = async (formData: FormData) => {
  'use server'

  let name = fromData.get('name')
  console.log('addTest: ' + name)
}
```

Os dados do formulário chegam através do parâmetro `formData`. A função `addTest` apenas mostra o conteúdo que veio do formulário. A string 'use server' no início da função `addTest` indica que a execução de `addTest` será do lado servidor. 

## Retornando Mensagem 

Quando a execução de uma função no estílo _Server Action_ termina, é necessário retornar uma mensagem avisando ao usuário se a ação enviada via formulário concluiu com sucesso ou se ocorreu alguma falha. No código a seguir é rotornado um objeto com o atributo `message` informando sobre o secesso ou falha na execução: 

```javascript
export async function createUser(formData: FormData) {

  ...

  try {
   
    ...

    return { message: 'User created!' }
  } catch (error) {
    ...
    return { message: 'Error creating user!' }
  } 

}
``` 
Considerando o código acima, como obter essa mensagem de erro no formulário? Uma alernativa é usar o _Hook_ [useActionState](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations#server-side-validation-and-error-handling) que permite atualizar estados com base no resultado de uma ação de formulário. Exemplo com base na página oficial do Next.js: 

```javascript
'use client'
 
import { useActionState } from 'react'
import { createUser } from '@/app/actions'
 
const initialState = {
  message: '',
}
 
export function Signup() {
  const [state, formAction] = useActionState(createUser, initialState)
 
  return (
    <form action={formAction}>
      <label htmlFor="email">Email</label>
      <input type="text" id="email" name="email" required />      
      <p>
        {state?.message}
      </p>
      <button>Sign up</button>
    </form>
  )
}
```
Para mais informações sobre o Hook `useActionState`, acesse a página oficial do React [clicando aqui](https://react.dev/reference/react/useActionState).


# Interface Gráfica 
## Alertas 
As mensagens de sucesso ou de erro depois de uma ação no formulário devem ser exibidas para os usuários. Essa seção apresenta um exemplo de como usar o compoente `Alert` do _Material UI_. As mensagens obtidas do retorno de uma ação de formulário são detectadas com um _Hook_ que monitora as mudanças de uma varável estado atrelada ao formulário. Assim o `userEffect` _Hook_ muda o estado de uma variável associda ao componente `Alert` quando uma mensagem chega do formulário. O código será explicado em mais detalhes a seguir. 

Exemplo de uso do hook `useState` do React:
```javascript
  const [openAlert, setOpenAlert] = React.useState(true)
```

O `useState` permite adicionar estado local a componentes funcionais do React. O estado é uma maneira de preservar alguns valores entre as renderizações do componente. Ele está sendo usado para criar uma variável de estado chamada `openAlert` e uma função para atualizar essa variável, chamada `setOpenAlert`.

- `openAlert`: Esta é a variável de estado atual. Seu valor inicial será o valor do argumento para `useState` (neste caso, `true`). 

- `setOpenAlert`: Esta é a função para atualizar `openAlert`. Quando a aplicação chama `setOpenAlert` com um novo valor, o React re-renderiza o componente com o novo valor de `openAlert`.

Então, sempre que for necessário alterar o valor de `openAlert`, é preciso chamar `setOpenAlert` com o novo valor. 

Exemplo de uso do hook `useEffect` do React: 
```javascript
  useEffect(() => {
    if (state?.message) {
      setOpenAlert(true)
    }
  }, [state])
``` 

O `useEffect` é um hook que permite executar efeitos colaterais em componentes funcionais. Efeitos colaterais são basicamente qualquer coisa que interage com o mundo fora da função do componente - como manipulação de dados, assinaturas, timers, manipulação manual do DOM, etc.

Neste caso específico, o efeito está verificando se a propriedade `message` do objeto `state` existe e não é `null` ou `undefined`. Se `message` existir, ele chama a função `setOpenAlert`, com o argumento `true`, para abrir uma componente alerta na interface do usuário.

O array `[state]` no final do `useEffect` é a lista de dependências do efeito. Isso significa que o efeito será executado sempre que o valor de `state` mudar. Se `state` for o mesmo entre renderizações, o `useEffect` não será executado.

A sintaxe `state?.message` é chamada de encadeamento opcional. Se `state` for `null` ou `undefined`, `state?.message` será `undefined`, e a tentativa de acessar `message` não causará um erro.


# Referências 
* [Next.js App Route Explained (Next.js Routing) | Next.js 14 Full Stack App Tutorial for Beginners](https://www.youtube.com/watch?v=vCOSTG10Y4o&t=575s)
* [Prisma | A melhor stack para MVPs: React + Next + Prisma](https://www.youtube.com/watch?v=AuR2tHgy1Y4&t=2672s)
* [Github Copilot](https://github.com/features/copilot/getting-started)
* [Layouts and Templates | Next.js](https://nextjs.org/docs/app/building-your-application/routing/layouts-and-templates) 
* [Mastering Next.js 14: A Comprehensive Tutorial for Web Developers](https://medium.com/@azizbergach/mastering-next-js-14-a-comprehensive-tutorial-for-web-developers-507ff2e86c8b)
* [Server Actions and Mutations](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations) 
* [Common mistakes with the Next.js App Router and how to fix them](https://vercel.com/blog/common-mistakes-with-the-next-js-app-router-and-how-to-fix-them)
* [Vídeo: Server Actions](https://youtu.be/vCOSTG10Y4o?si=uiR2jOptHXE9ygx1&t=11158)
* [React Hook - useActionState](https://react.dev/reference/react/useActionState)
* [React from](https://react.dev/reference/react-dom/components/form#handle-form-submission-with-a-server-action) 
* [Exemplo de código com useActionState](https://github.com/vercel/next.js/blob/canary/examples/next-forms/app/add-form.tsx) 

