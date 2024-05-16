Conceitos importantes sobre JavaScript para a compreensão desse projeto. 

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

# Referências 

* [ChatGPT](https://chatgpt.com/) 
* [Github Copilot](https://github.com/features/copilot/getting-started)
