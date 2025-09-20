# 🎯 ENEM Express

> Sistema inteligente de correção de redações ENEM com IA e biblioteca de estudos

[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Express](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google/)

## ✨ Funcionalidades Principais

### 🤖 Correção Inteligente de Redações
- **IA Google Gemini**: Análise precisa baseada nos critérios oficiais do ENEM
- **5 Competências**: Avaliação completa por competência (0-200 pontos cada)
- **Feedback Detalhado**: Comentários específicos e sugestões de melhoria
- **Pontos Fortes/Fracos**: Identificação clara de aspectos a desenvolver

### 📚 Biblioteca de Estudos
- **Organização por Matérias**: Biologia, Matemática, Química, Física, História, Geografia, Português, Literatura
- **Upload de PDFs**: Sistema inteligente de categorização automática
- **Busca e Filtros**: Encontre conteúdo rapidamente
- **Visualizador Integrado**: Leia PDFs diretamente na plataforma

### 🎨 Interface Moderna
- **Design Responsivo**: Funciona perfeitamente em desktop, tablet e mobile
- **Modo Escuro/Claro**: Adaptação automática às preferências do usuário
- **Componentes Acessíveis**: Interface inclusiva e otimizada
- **Navegação Intuitiva**: UX pensada para estudantes

## 🚀 Tecnologias Utilizadas

### Frontend
- **React 18** + **TypeScript**
- **Vite** (Build tool ultra-rápido)
- **Tailwind CSS** (Styling utility-first)
- **Radix UI** (Componentes acessíveis)
- **React Query** (Gerenciamento de estado)
- **Wouter** (Roteamento leve)

### Backend
- **Express.js** + **TypeScript**
- **PostgreSQL** (Banco de dados)
- **Drizzle ORM** (Type-safe SQL)
- **Google Gemini AI** (Correção inteligente)
- **Multer** (Upload de arquivos)
- **Replit Object Storage** (Armazenamento)

## 📦 Instalação e Execução

### Pré-requisitos
- Node.js 18+
- PostgreSQL
- Chave API do Google Gemini

### Configuração Local

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/enem-express.git
cd enem-express

# 2. Instale as dependências
npm install

# 3. Configure variáveis de ambiente
cp .env.example .env
# Edite .env com suas chaves

# 4. Configure o banco de dados
npm run db:push

# 5. Inicie o servidor de desenvolvimento
npm run dev
```

### Variáveis de Ambiente Necessárias

```env
# Banco de Dados
DATABASE_URL=postgresql://username:password@localhost:5432/enem_express

# Google Gemini AI
GEMINI_API_KEY=sua_chave_gemini_aqui

# Opcionais (para Replit)
PGHOST=localhost
PGPORT=5432
PGUSER=postgres
PGPASSWORD=sua_senha
PGDATABASE=enem_express
```

## 🏗️ Estrutura do Projeto

```
enem-express/
├── 📱 client/                    # Frontend React
│   ├── src/
│   │   ├── 🧩 components/        # Componentes reutilizáveis
│   │   │   ├── ui/               # Componentes base (shadcn)
│   │   │   ├── layout/           # Layout e navegação
│   │   │   └── upload/           # Sistema de upload
│   │   ├── 📄 pages/             # Páginas da aplicação
│   │   │   ├── home.tsx          # Página inicial
│   │   │   ├── essay.tsx         # Correção de redação
│   │   │   ├── library.tsx       # Biblioteca
│   │   │   └── category/         # Páginas por matéria
│   │   ├── 🪝 hooks/             # Custom hooks
│   │   └── 📚 lib/               # Utilitários
│   └── index.html
├── 🔧 server/                    # Backend Express
│   ├── routes.ts                 # Rotas da API
│   ├── storage.ts                # Camada de dados
│   ├── gemini.ts                 # Integração IA
│   └── db.ts                     # Configuração DB
├── 🔗 shared/                    # Schemas compartilhados
│   └── schema.ts                 # Modelos Drizzle
├── 📋 package.json               # Dependências
└── ⚙️ drizzle.config.ts          # Configuração ORM
```

## 🎯 Como Usar

### 1. 📝 Correção de Redação
1. Acesse a página "Redação"
2. Digite ou cole seu texto
3. Clique em "✨ Corrigir agora"
4. Receba feedback detalhado das 5 competências

### 2. 📚 Gerenciar Biblioteca
1. Vá para "Biblioteca"
2. Escolha uma matéria
3. Faça upload de PDFs (até 10 por vez, 50MB cada)
4. Organize e acesse seus materiais

### 3. 👤 Perfil e Histórico
1. Acesse seu perfil
2. Veja histórico de redações corrigidas
3. Acompanhe sua evolução

## 🤝 Contribuindo

Contribuições são muito bem-vindas! Para contribuir:

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

### 📋 Roadmap

- [ ] Sistema de usuários completo
- [ ] Dashboard de analytics
- [ ] Exercícios por competência
- [ ] Simulados completos
- [ ] App mobile
- [ ] Integração com outras IAs

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 🆘 Suporte

- 📧 **Email**: [seu-email@dominio.com]
- 💬 **Issues**: [GitHub Issues](https://github.com/seu-usuario/enem-express/issues)
- 📖 **Documentação**: [Wiki do projeto](https://github.com/seu-usuario/enem-express/wiki)

---

<div align="center">

**⭐ Se este projeto te ajudou, considere dar uma estrela! ⭐**

Desenvolvido com ❤️ para estudantes do ENEM

</div>