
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

No Next.js 14 o atributo `action` do formulário HTML tem um papel de permitir acesso aos dados do formulário e enviá-los para a função associada a este atributo. No exemplo acima é a função `addTest`. O código abaixo, do arquivo `app\lib\action.ts`, implementa a função `addTest`: 

```javascript
export const addTest = async (formData: FormData) => {
  'use server'

  let name = fromData.get('name')
  console.log('addTest: ' + name)
}
```

Os dados do formulário chegam através do parâmetro `formData`. A função `addTest` apenas mostra o conteúdo que veio do formulário. A string 'use server' no início da função `addTest` indica que a execução de `addTest` será do lado servidor. 

## Retornando Mensagem 

Quando a execução de uma função no estilo _Server Action_ termina, é necessário retornar uma mensagem avisando ao usuário se a ação enviada via formulário concluiu com sucesso ou se ocorreu alguma falha. No código a seguir é retornado um objeto com o atributo `message` informando sobre o secesso ou falha na execução: 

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
Considerando o código acima, como obter essa mensagem de erro no formulário? Uma alternativa é usar o _Hook_ [useActionState](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations#server-side-validation-and-error-handling) que permite atualizar estados com base no resultado de uma ação de formulário. Exemplo com base na página oficial do Next.js: 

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
As mensagens de sucesso ou de erro depois de uma ação no formulário devem ser exibidas para os usuários. Essa seção apresenta um exemplo de como usar o componente `Alert` do _Material UI_. As mensagens obtidas do retorno de uma ação de formulário são detectadas com um _Hook_ que monitora as mudanças de uma varável estado atrelada ao formulário. Assim, o `userEffect` _Hook_ muda o estado de uma variável associada ao componente `Alert` quando uma mensagem chega do formulário. O código será explicado em mais detalhes a seguir. 

Exemplo de uso do hook `useState` do React:
```javascript
  const [openAlert, setOpenAlert] = React.useState(true)
```

O `useState` permite adicionar estado local a componentes funcionais do React. O estado é uma maneira de preservar alguns valores entre as renderizações do componente. Ele está sendo usado para criar uma variável de estado chamada `openAlert` e uma função para atualizar essa variável, chamada `setOpenAlert`.

- `openAlert` é a variável de estado atual. Seu valor inicial será o valor do argumento para `useState` (neste caso, `true`). 

- `setOpenAlert` é a função para atualizar `openAlert`. Quando a aplicação chama `setOpenAlert` com um novo valor, o React re-renderiza o componente com o novo valor de `openAlert`.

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

O vetor `[state]` no final do `useEffect` é a lista de dependências do efeito. Isso significa que o efeito será executado sempre que o valor de `state` mudar. Se `state` for o mesmo entre renderizações, o `useEffect` não será executado.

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

