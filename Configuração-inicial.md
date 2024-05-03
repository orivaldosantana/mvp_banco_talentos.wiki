# Criando o projeto

## Instalação

Versões

- Next.js 14.0.3
- Node 18.19.0
- Npm 10.2.4

```bash
npx create-next-app .

npm install react-icons --save
```

## Execução

```bash
npm run dev
```
Observação: quando executar pela primeira vez, após baixar o projeto, use `npm install`

## CSS

Usando o css

```javascript
import styles from './page.module.css'
<div className={styles.description}>Estilizado</div>
```

## Configuração do ambiente 

### Instalação de _plugins_

O ESLint ajuda a encontrar problemas no código e corrigi-los. 

Ajuda na sintaxe de _react hooks_:  
```
npm install eslint-plugin-react-hooks --save-dev
``` 


```
npm install prettier eslint-config-prettier -D
```

### Configuração 

No arquivo de configuração do Prettier (`.prettierrc`): 
```
{
  "trailingComma": "none",
  "semi": false,
  "singleQuote": true
}
```

## Referências

- [NextJS Documentation](https://nextjs.org/docs)
- [Biblioteca de icones](https://react-icons.github.io/react-icons/icons/ai/)
- [NextJS Tutorial: Setting up your database ](https://nextjs.org/learn/dashboard-app/setting-up-your-database)
