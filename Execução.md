# Projeto
 
Execução em modo de desenvolvimento:  
```bash
npm run dev
```

Crie o arquivo `.evn.local` com as variáveis de ambiente para o banco de dados: 
```env
DATABASE_URL=postgresql://...
SHADOW_DATABASE_URL=postgresql://...
```

Observação: quando executar pela primeira vez, após baixar o projeto, use `npm install`

# Banco de dados 
Executando o _Prisma Studio_:
```bash
npx prisma studio
```
