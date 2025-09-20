# 🚀 GUIA: Transferir ENEM Express para GitHub

## 📋 Pré-requisitos
- Conta no GitHub
- Git instalado no seu computador
- Terminal/CMD

## 📥 Passo 1: Download do Projeto

### Opção A - Export do Replit:
1. No Replit, clique nos 3 pontos no painel de arquivos
2. Selecione **"Export as zip"**
3. Baixe o arquivo ZIP completo

### Opção B - Arquivos específicos:
Certifique-se de baixar estas pastas/arquivos principais:
```
✅ client/          (frontend React)
✅ server/          (backend Express)  
✅ shared/          (schemas compartilhados)
✅ package.json     (dependências)
✅ package-lock.json
✅ tsconfig.json
✅ vite.config.ts
✅ tailwind.config.ts
✅ drizzle.config.ts
✅ .gitignore       (já configurado)
✅ components.json
✅ postcss.config.js
```

### ❌ NÃO incluir:
```
❌ node_modules/
❌ dist/
❌ download-build/
❌ *.tar.gz
❌ .git/ (será recriado)
```

## 🐙 Passo 2: Criar Repositório no GitHub

1. Acesse [github.com](https://github.com)
2. Clique em **"New repository"**
3. Configure:
   - **Name**: `enem-express`
   - **Description**: `Sistema de correção de redações ENEM com IA`
   - **Visibility**: Public ou Private
   - ✅ **Add README.md**
   - ❌ **Não** adicione .gitignore (já temos)
4. Clique **"Create repository"**

## 💻 Passo 3: Upload do Código

### Via Terminal (Recomendado):

```bash
# 1. Extrair o projeto baixado
cd caminho/para/pasta/extraida

# 2. Inicializar Git
git init

# 3. Adicionar origin (substitua SEU_USUARIO e REPO)
git remote add origin https://github.com/SEU_USUARIO/enem-express.git

# 4. Configurar branch principal
git branch -M main

# 5. Adicionar arquivos
git add .

# 6. Primeiro commit
git commit -m "🚀 Initial commit: ENEM Express - Sistema de correção de redações"

# 7. Push para GitHub
git push -u origin main
```

### Via GitHub Web (Alternativa):

1. No repositório criado, clique **"uploading an existing file"**
2. Arraste todos os arquivos/pastas do projeto
3. Escreva commit message: `🚀 Initial commit: ENEM Express`
4. Clique **"Commit changes"**

## 🔧 Passo 4: Configurar Variáveis de Ambiente

No GitHub, vá em **Settings → Secrets and variables → Actions** e adicione:

### Para Deploy:
```
GEMINI_API_KEY=sua_chave_aqui
DATABASE_URL=sua_database_url
```

## 📋 Passo 5: Testar Localmente

Depois do clone:

```bash
# Instalar dependências
npm install

# Configurar ambiente
cp .env.example .env
# Editar .env com suas chaves

# Executar migrations
npm run db:push

# Iniciar desenvolvimento
npm run dev
```

## 🚀 Funcionalidades do Projeto

- ✅ Sistema de correção de redações com IA (Google Gemini)
- ✅ Upload de PDFs organizados por matéria
- ✅ Biblioteca de conteúdos educacionais
- ✅ Interface responsiva e moderna
- ✅ Banco de dados PostgreSQL
- ✅ Autenticação de usuários
- ✅ Sistema de competências ENEM

## 📂 Estrutura do Projeto

```
enem-express/
├── client/              # Frontend React + Vite
│   ├── src/
│   │   ├── components/  # Componentes UI
│   │   ├── pages/       # Páginas da aplicação
│   │   └── lib/         # Utilitários
├── server/              # Backend Express
│   ├── routes.ts        # Rotas da API
│   ├── storage.ts       # Camada de dados
│   └── gemini.ts        # Integração IA
├── shared/              # Schemas compartilhados
└── package.json         # Dependências
```

## 🔗 Links Úteis

- **Demo**: [Link quando hospedado]
- **Documentação**: Ver README.md
- **Issues**: Use GitHub Issues para bugs
- **Contribuições**: Pull Requests são bem-vindos!

---

✨ **Parabéns!** Seu projeto ENEM Express agora está no GitHub! 🎉