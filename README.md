# 🚗 A7Brilhooo Estética Automotiva

Sistema completo de agendamento online para serviços de estética automotiva, desenvolvido com tecnologias modernas e design premium.

![A7Brilhooo](https://img.shields.io/badge/Status-Produção-success)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-43853D?logo=node.js&logoColor=white)

## 📋 Sobre o Projeto

A7Brilhooo é uma plataforma completa de agendamento online para serviços automotivos premium. O sistema oferece:

- ✅ **Agendamento Online** - Clientes agendam serviços facilmente
- 🎬 **Galeria de Vídeos** - Showcase do trabalho (YouTube, Instagram ou upload direto)
- 🤖 **Assistente IA Gideon** - 3 assistentes especializados para gerenciar o sistema
- 📊 **Painel Administrativo** - Gestão completa de serviços, agendamentos e vídeos
- 🎮 **Easter Egg** - Jogo secreto Level Devil (A7game)
- 📱 **Design Responsivo** - Funciona perfeitamente em mobile e desktop
- 🌙 **Dark Mode** - Interface elegante em modo escuro

## 🚀 Tecnologias Utilizadas

### Frontend
- **React 18** - Interface de usuário
- **TypeScript** - Tipagem estática
- **Vite** - Build tool ultrarrápido
- **Tailwind CSS** - Estilização
- **Shadcn/ui** - Componentes UI
- **TanStack Query** - Gerenciamento de estado do servidor
- **Wouter** - Roteamento leve

### Backend
- **Node.js** - Runtime JavaScript
- **Express** - Framework web
- **PostgreSQL** - Banco de dados (via Neon)
- **Drizzle ORM** - ORM TypeScript-first
- **Session Auth** - Autenticação baseada em sessão
- **Object Storage** - Armazenamento de vídeos (Replit)

### IA & Automação
- **OpenAI GPT-4** - Assistentes conversacionais Gideon
- **Function Calling** - Extração inteligente de dados

## 📁 Estrutura do Projeto

```
A7Brilhooo/
├── client/                 # Frontend React
│   ├── src/
│   │   ├── components/    # Componentes reutilizáveis
│   │   ├── pages/         # Páginas da aplicação
│   │   ├── lib/           # Utilidades e configurações
│   │   └── main.tsx       # Ponto de entrada
│   └── index.html         # HTML principal
│
├── server/                # Backend Express
│   ├── routes.ts         # Rotas da API
│   ├── storage.ts        # Interface de armazenamento
│   ├── db.ts             # Configuração do banco
│   ├── objectStorage.ts  # Gerenciamento de uploads
│   └── index.ts          # Servidor principal
│
├── shared/               # Código compartilhado
│   └── schema.ts        # Schemas Drizzle + Zod
│
└── attached_assets/     # Assets estáticos
    └── generated_images/ # Imagens geradas
```

## 🎯 Funcionalidades Principais

### 👥 Para Clientes
- Visualização de serviços disponíveis
- Agendamento online simples e rápido
- Galeria de vídeos dos trabalhos
- Contato direto via WhatsApp
- Chat com assistente IA para dúvidas

### 👨‍💼 Para Administradores
- Painel completo de gerenciamento
- CRUD de serviços automotivos
- Gestão de agendamentos
- Upload de vídeos (direto ou via URL)
- 3 assistentes Gideon especializados:
  - **Gideon Principal** - Chat geral e suporte
  - **Gideon Vídeos** - Adicionar vídeos via IA
  - **Gideon Editor** - Editar vídeos existentes

### 🎬 Sistema de Vídeos Híbrido
- Suporte a **links do YouTube/Instagram**
- **Upload direto** de arquivos de vídeo
- **CTA automático** ao final de todos os vídeos
- Player responsivo e otimizado

### 🎮 Easter Egg - A7game
- Jogo secreto inspirado em Level Devil
- Acesso via combinação especial no chat
- Sistema de pontuação e níveis
- Trapaças desbloqueáveis

## ⚙️ Instalação e Configuração

### Pré-requisitos
- Node.js 18+ 
- PostgreSQL (ou conta Neon)
- Conta OpenAI (para assistentes IA)

### Passo a Passo

1. **Clone o repositório**
```bash
git clone https://github.com/seu-usuario/a7brilhooo.git
cd a7brilhooo
```

2. **Instale as dependências**
```bash
npm install
```

3. **Configure as variáveis de ambiente**

Crie um arquivo `.env` na raiz do projeto:

```env
# Banco de Dados
DATABASE_URL=sua_url_postgresql
PGHOST=seu_host
PGUSER=seu_usuario
PGPASSWORD=sua_senha
PGDATABASE=seu_banco
PGPORT=5432

# Sessão
SESSION_SECRET=seu_secret_aqui

# OpenAI (para Gideon IA)
OPENAI_API_KEY=sua_chave_openai

# Object Storage (Replit)
DEFAULT_OBJECT_STORAGE_BUCKET_ID=seu_bucket_id
PUBLIC_OBJECT_SEARCH_PATHS=caminho_publico
PRIVATE_OBJECT_DIR=caminho_privado
```

4. **Configure o banco de dados**
```bash
npm run db:push
```

5. **Inicie o servidor de desenvolvimento**
```bash
npm run dev
```

6. **Acesse a aplicação**
```
http://localhost:5000
```

## 🔐 Credenciais Padrão

**Admin Login:**
- Usuário: `admin`
- Senha: `A7adm2025`

⚠️ **IMPORTANTE**: Altere a senha padrão após o primeiro acesso!

## 📦 Scripts Disponíveis

```bash
npm run dev          # Inicia servidor de desenvolvimento
npm run build        # Build para produção
npm run db:push      # Sincroniza schema do banco
npm run db:studio    # Abre Drizzle Studio
```

## 🎨 Design e UX

- **Paleta de Cores**: Preto, cinza e dourado (inspirado em marcas premium automotivas)
- **Tipografia**: 
  - Oswald (títulos)
  - Inter (corpo)
  - Rajdhani (números/destaques)
- **Dark Mode First**: Interface otimizada para modo escuro
- **Mobile First**: Responsivo e touch-friendly

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para:

1. Fazer um Fork do projeto
2. Criar uma Branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Add: Minha nova feature'`)
4. Push para a Branch (`git push origin feature/MinhaFeature`)
5. Abrir um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👨‍💻 Autor

**A7Brilhooo Team**
- Rafael & Andressa (Co-proprietários)

## 📞 Contato

- 📱 WhatsApp: [Clique aqui](https://wa.me/seu_numero)
- 🌐 Website: [a7brilhooo.com](https://seu-site.com)
- 📧 Email: contato@a7brilhooo.com

---

⭐ Se este projeto foi útil para você, considere dar uma estrela no GitHub!

**Desenvolvido com ❤️ para o mercado de estética automotiva brasileira** 🚗✨
