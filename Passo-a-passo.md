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

# Começar o uso do Prisma 



