# Rotas

No Next.js, o roteamento é baseado no sistema de arquivos, o que significa que as rotas são definidas com base na estrutura de diretórios e arquivos em seu projeto.

Resumo do funcionamento de rotas:

1. Todas as páginas são armazenadas na pasta `pages`. Cada arquivo `.js`, `.jsx`, `.ts`, ou `.tsx` nesta pasta corresponde a uma rota na sua aplicação.

2. O arquivo `pages/index.js` (ou `index.tsx` para TypeScript) corresponde à rota raiz (`/`) do seu site.

3. Outros arquivos na pasta `pages` correspondem a rotas com o mesmo nome do arquivo. Por exemplo, `pages/about.js` corresponderia à rota `/about`.

4. Se você criar uma pasta dentro de `pages`, ela representará um segmento de rota. Por exemplo, se você tiver um arquivo em `pages/blog/first-post.js`, ele corresponderá à rota `/blog/first-post`.

5. O Next.js também suporta rotas dinâmicas. Por exemplo, `pages/posts/[id].js` corresponderia a qualquer rota na forma de `/posts/1`, `/posts/2`, etc., onde `1`, `2` são parâmetros dinâmicos que você pode acessar em seu componente de página.


# Referências 
* [Next.js App Route Explained (Next.js Routing) | Next.js 14 Full Stack App Tutorial for Beginners](https://www.youtube.com/watch?v=vCOSTG10Y4o&t=575s)
* [Github Copilot](https://github.com/features/copilot/getting-started)

