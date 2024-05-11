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
 <Box sx={{ borderBottom: 2, borderBottomColor: '#bec9f2'}}> 
    <h1>MVP Banco de Talentos</h1>
 </Box>
```
A propriedade `sx` é utilizada para aplicar estilos específicos diretamente ao componente.

# Banco de Dados 

## Prisma 



# Referências 
* [Next.js App Route Explained (Next.js Routing) | Next.js 14 Full Stack App Tutorial for Beginners](https://www.youtube.com/watch?v=vCOSTG10Y4o&t=575s)
* [Github Copilot](https://github.com/features/copilot/getting-started)
* [Layouts and Templates | Next.js](https://nextjs.org/docs/app/building-your-application/routing/layouts-and-templates) 
