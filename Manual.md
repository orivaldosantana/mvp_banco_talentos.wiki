# JavaScript 

## Implementação de funções 

### Implementação padrão 
```javascript 
export default function NomeDaFuncao() {
   ...
}
````
Essa linha de código define e exporta uma função chamada `NomeDaFuncao`. Esta função é um componente funcional do React. De maneira detalhada:
- `export default`: Isso é uma instrução de exportação em JavaScript. `default` significa que esta é a exportação padrão deste módulo. Cada módulo pode ter apenas uma exportação padrão. Quando você importa este módulo em outro arquivo, você pode nomear a importação como quiser.
- `function`: Isso define uma função JavaScript.
- `ReportPage()`: Isso é o nome da função. Os parênteses após o nome indicam que esta é uma função. Eles também podem conter parâmetros, mas neste caso, a função não tem parâmetros.
- `{}`: Estas são as chaves que contêm o corpo da função. Qualquer código que você colocar aqui será executado quando a função for chamada.

No contexto do React, um componente funcional é uma função JavaScript que retorna JSX. O JSX que a função retorna é o que o React renderiza no DOM. Por exemplo, a função `ReportPage` pode retornar algum JSX que representa a página de relatório:

```javascript
export default function ReportPage() {
  return (
    <div>
      <h1>Report Page</h1>
      {/* mais JSX aqui */}
    </div>
  );
}
```

Neste exemplo, sempre que o componente `ReportPage` é renderizado, ele renderiza um `div` contendo um `h1` com o texto "Report Page".

### Funções de seta

Uma função de seta é uma sintaxe mais curta para escrever funções em JavaScript e TypeScript. Ela foi introduzida no ES6 (ECMAScript 2015) e oferece algumas vantagens sobre as funções tradicionais.

Aqui está a sintaxe básica de uma função de seta:

```javascript
const myFunction = () => {
  // código da função aqui
}
```

Algumas características das funções de seta incluem:

- **Sintaxe concisa**: As funções de seta têm uma sintaxe mais curta em comparação com as funções tradicionais. Por exemplo, a função `function(a, b) { return a + b; }` pode ser escrita como `(a, b) => a + b` usando a sintaxe de função de seta.

- **Não vinculam seu próprio `this`**: As funções de seta não criam seu próprio contexto para `this`. Em vez disso, `this` é herdado do escopo de fechamento. Isso pode ser útil ao lidar com callbacks e eventos.

- **Sempre anônimas**: As funções de seta são sempre anônimas, o que significa que elas não têm seu próprio nome. No entanto, elas podem ser atribuídas a variáveis, como no exemplo acima.

## Importando funções 

Quando um arquivo contem várias funções disponíveis para serem exportadas (módulo) é possível importar uma função específica utilizando a sintaxe abaixo: 
```javascript
import { nomeDaFuncao } from '../../local/do/módulo'
```

Explicando cada parte:
- `import`: Esta é a palavra-chave que inicia a instrução de importação.
- `{ nomeDaFuncao }`: Isso é chamado de importação nomeada. Estamos importando especificamente a função `nomeDaFuncao` do módulo. 
- `from`: Esta é outra palavra-chave que é usada para especificar de qual módulo estamos importando.
- `'../../local/do/módulo'`: Este é o caminho para o módulo que estamos importando. O `..` no início do caminho significa que estamos subindo um níveis na estrutura de pastas do nosso projeto.

# Operações assíncronas

Operações assíncronas em JavaScript são aquelas que permitem que o código continue a ser executado enquanto espera que algo aconteça, sem bloquear o restante do programa. Isso é útil para operações que levam algum tempo, como solicitações de rede, leitura de arquivos ou consultas a um banco de dados.

Por exemplo, se for realizada uma solicitação de rede para buscar dados de uma API, essa solicitação pode levar algum tempo para ser concluída. Em vez de bloquear todo o programa enquanto espera pela resposta, o JavaScript permite a execução de outro código. Quando a resposta da rede finalmente chega, o programa pode usar uma função de callback, uma Promise ou a sintaxe async/await para lidar com a resposta.

Aqui está um exemplo de uma operação assíncrona usando fetch, que é uma função de rede assíncrona:

```javascript
fetch('https://api.example.com/data')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

Neste exemplo, `fetch` retorna uma Promise que se resolve para a resposta da rede. A função `then` é usada para especificar o que deve acontecer quando a Promise é resolvida. O código dentro de `then` só é executado quando a resposta da rede é recebida, mas o restante do programa pode continuar a ser executado enquanto espera pela resposta. 

## Promise 

Uma Promise em JavaScript é um objeto que representa a eventual conclusão ou falha de uma operação assíncrona. Basicamente, é uma maneira de lidar com operações assíncronas sem bloquear a execução do restante do código.

Uma Promise pode estar em um de três estados:

- `pending`: O estado inicial, nem cumprido nem rejeitado.
- `fulfilled`: Significa que a operação foi concluída com sucesso.
- `rejected`: Significa que a operação falhou.

Uma Promise é dita "settled" se estiver em qualquer estado, exceto `pending`.

Aqui está um exemplo de como criar uma Promise:

```javascript
let promise = new Promise((resolve, reject) => {
  // a função executor é chamada automaticamente

  // após 1 segundo sinalizar que a tarefa está concluída com o resultado "done"
  setTimeout(() => resolve("done"), 1000);
});
```

Você pode usar o método `.then` para especificar o que deve acontecer quando a Promise é resolvida ou o método `.catch` para lidar com qualquer erro. Ambos retornam uma nova Promise, permitindo que você encadeie Promises para operações assíncronas complexas.

```javascript
promise
  .then(result => console.log(result))  // "done"
  .catch(error => console.log(error));
```

A sintaxe `async/await` introduzida no ES2017 oferece uma maneira alternativa de trabalhar com Promises que pode ser mais fácil de ler e escrever.

## Promises com _async/await_ 

As palavras-chave `async` e `await` são usadas para trabalhar com Promises de uma maneira mais confortável e fácil de ler:

- `async` é usada para declarar uma função como assíncrona. Uma função assíncrona é uma função que retorna uma Promise. Se uma função assíncrona retorna um valor que não é uma Promise, JavaScript automaticamente o envolve em uma Promise resolvida com esse valor.

```javascript
async function foo() {
  return 1;
}

foo().then(console.log); // logs 1
```

- `await` só pode ser usada dentro de uma função assíncrona e é usada para pausar a execução da função até que a Promise seja resolvida ou rejeitada. O valor resultante pode então ser usado como um valor normal, não-Promise.

```javascript
async function foo() {
  const promise = new Promise((resolve, reject) => {
    setTimeout(() => resolve("done!"), 1000)
  });

  const result = await promise; // espera até a promise ser resolvida

  console.log(result); // "done!"
}

foo();
```

Neste exemplo, `await` é usado para pausar a execução de `foo` até que a Promise seja resolvida, e então o valor resolvido é atribuído a `result`.

Essas palavras-chave permitem a escrita de código assíncrono que se parece mais com código síncrono tradicional, o que pode torná-lo mais fácil de ler e entender.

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

