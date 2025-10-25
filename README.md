# 🎓 EduBrasil - Plataforma Educacional

Plataforma educacional brasileira moderna e responsiva desenvolvida com React, TypeScript e Tailwind CSS.

## 🚀 Deploy no GitHub Pages

### Passo a Passo:

#### 1️⃣ **Criar Repositório no GitHub**
1. Acesse [github.com](https://github.com) e faça login
2. Clique em **"New repository"** (botão verde)
3. Escolha um nome, exemplo: `edubrasil-plataforma`
4. Marque como **Public** (obrigatório para GitHub Pages gratuito)
5. Clique em **"Create repository"**

#### 2️⃣ **Fazer Upload dos Arquivos**
Você tem duas opções:

**Opção A - Upload Direto (Mais Fácil):**
1. Na página do seu repositório novo, clique em **"uploading an existing file"**
2. Arraste TODOS os arquivos e pastas do projeto
3. Adicione uma mensagem: "Initial commit - EduBrasil Platform"
4. Clique em **"Commit changes"**

**Opção B - Via Git (Linha de Comando):**
```bash
git init
git add .
git commit -m "Initial commit - EduBrasil Platform"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/edubrasil-plataforma.git
git push -u origin main
```

#### 3️⃣ **Configurar GitHub Pages**
1. No seu repositório, vá em **Settings** (configurações)
2. No menu lateral, clique em **Pages**
3. Em **Source**, selecione **"GitHub Actions"**
4. O deploy será automático! 🎉

#### 4️⃣ **Acessar o Site**
- Após alguns minutos, seu site estará em:
- `https://SEU-USUARIO.github.io/edubrasil-plataforma/`

**Substitua "SEU-USUARIO" pelo seu nome de usuário do GitHub**

---

## 📁 Estrutura do Projeto

```
edubrasil/
├── App.tsx                 # Componente principal
├── components/             # Componentes React
│   ├── Header.tsx         # Cabeçalho com navegação
│   ├── HeroBanner.tsx     # Banner de boas-vindas
│   ├── FeaturedClasses.tsx # Aulas em destaque
│   ├── SubjectAreas.tsx   # Disciplinas
│   ├── StudentProgress.tsx # Progresso do aluno
│   ├── RecentSimulations.tsx # Simulados
│   ├── ProjectTimeline.tsx # Cronograma
│   └── Footer.tsx         # Rodapé
├── styles/
│   └── globals.css        # Estilos globais
└── .github/
    └── workflows/
        └── deploy.yml     # Automação de deploy
```

## 🛠️ Funcionalidades

- ✅ Header responsivo com navegação
- ✅ Banner principal de boas-vindas
- ✅ Aulas em destaque por disciplina
- ✅ Seções organizadas (Português, Matemática, Ciências, História)
- ✅ Área de progresso do aluno com gráficos
- ✅ Simulados recentes
- ✅ Cronograma visual do projeto
- ✅ Rodapé com informações de contato
- ✅ Design totalmente responsivo
- ✅ Componentes reutilizáveis

## 🎨 Tecnologias Utilizadas

- **React** - Biblioteca para interfaces
- **TypeScript** - Tipagem estática
- **Tailwind CSS** - Estilização
- **Shadcn/ui** - Componentes de UI
- **Recharts** - Gráficos e visualizações
- **Lucide React** - Ícones

## 📱 Responsividade

O site é totalmente responsivo e funciona perfeitamente em:
- 📱 Celulares (320px+)
- 📱 Tablets (768px+)
- 💻 Desktops (1024px+)
- 🖥️ Telas grandes (1280px+)

## 📧 Contato

Para dúvidas ou sugestões sobre a plataforma EduBrasil:
- 📧 Email: contato@edubrasil.com.br
- 📞 Telefone: (11) 1234-5678

---

## 🔄 Atualizações Futuras Planejadas

- [ ] Sistema de autenticação de usuários
- [ ] Integração com banco de dados (Supabase)
- [ ] Sistema de comentários nas aulas
- [ ] Certificados de conclusão
- [ ] Modo escuro
- [ ] Notificações de progresso

---

**Desenvolvido com ❤️ para educação brasileira**
