# Criando o projeto

## Instalação

Versões

- Next.js 14.2.3
- Node 18.19.0
- Npm 10.2.4

Criado os arquivos básicos para a aplicação:  
```bash
npx create-next-app@latest .
```

### Instalação de pacotes 

Material UI: 
```bash
npm install @mui/material @emotion/react @emotion/styled

npm install @mui/icons-material
```

Para instalar o Prisma como uma dependência de desenvolvimento:
```bash
npm install --save-dev prisma
```
A dependência de desenvolvimento não é instalada quando o projeto for implantado em um ambiente de produção.

Para instalar o `Prisma Client` como uma dependência de produção:
```bash
npm install @prisma/client
```
Esse comando instala o `Prisma Client` como uma dependência de produção, o que significa que ele será instalado quando o projeto for implantado em um ambiente de produção.

A biblioteca `bcryptjs` é usada para criptografar a senha do usuário, antes de cadastrar no banco de dados:
```bash
npm i bcryptjs 
```

Biblioteca para autenticação: 
```bash
npm i next-auth@5.0.0-beta.3
``` 

## CSS

Usando o css

```javascript
import styles from './page.module.css'
<div className={styles.description}>Estilizado</div>
```

Uso de ícones do Material UI: 
```javascript
import { Dashboard } from '@mui/icons-material'

<Dashboard /> 
``` 
Para mais informações visite: 
* [Material Icons](https://fonts.google.com/icons?icon.set=Material+Icons)
* [Docs - Material UI Icons](https://mui.com/material-ui/icons/)


## Configuração do ambiente 

### Variáveis de ambiente 

Arquivo `.local.env` e conexão com o banco de dados neon.tech:
``` 
DATABASE_URL=postgresql://user:xxxx@xx.xxx
SHADOW_DATABASE_URL=postgresql://user:xxxx@xx.xxx
```


### Instalação de _plugins_

Na área de "Extensões" do _visual studio code_ instale os seguintes _plugins_: 
* Prettier - Code formatter 
* ESLint 

### Instalação de pacotes

Comando para instalar `prettier` e `eslint-config-prettier` como dependências de desenvolvimento:
```
npm install prettier eslint-config-prettier -D
```

`prettier` é uma ferramenta de formatação de código que suporta várias linguagens e integra-se com a maioria dos editores de texto. O Prettier ajuda a manter seu código consistente em termos de estilo.

`eslint-config-prettier` é uma configuração do ESLint que desativa todas as regras que são desnecessárias ou podem entrar em conflito com o Prettier. O ESLint é uma ferramenta de _linting_ que ajuda a encontrar e corrigir problemas no seu código JavaScript.


Instala o pacote `eslint-plugin-react-hooks` como uma dependência de desenvolvimento:
```
npm install eslint-plugin-react-hooks --save-dev
``` 

`eslint-plugin-react-hooks` é um plugin para o ESLint que impõe as regras dos Hooks do React. Hooks são uma funcionalidade do React que permite que você use o estado e outros recursos do React sem escrever uma classe.

### Configuração 

Comando para configurar o ESLint: 
```
npx eslint --init
```


No arquivo de configuração do Prettier (`.prettierrc`): 
```
{
  "trailingComma": "none",
  "semi": false,
  "singleQuote": true
}
``` 

A configuração acima especifica que não deve haver vírgulas finais (`"trailingComma": "none"`), não deve haver ponto e vírgula no final das instruções (`"semi": false`) e as aspas simples devem ser usadas em vez de aspas duplas (`"singleQuote": true`).

## Referências
- [Github Copilot](https://github.com/features/copilot) 
- [NextJS Documentation](https://nextjs.org/docs)
- [Next.js Project Structure](https://nextjs.org/docs/getting-started/project-structure) 
- [Biblioteca de icones](https://react-icons.github.io/react-icons/icons/ai/)
- [NextJS Tutorial: Setting up your database ](https://nextjs.org/learn/dashboard-app/setting-up-your-database)
- [Iniciando DO ZERO com NextJS 14](https://www.youtube.com/watch?v=btoUed8wg20)
- [7 CONCEITOS DO TYPESCRIPT QUE VOCÊ DEVE SABER](https://www.youtube.com/watch?v=7DhlW2HvztE)
