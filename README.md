# Portfólio e Currículo — Amanda Freitas

Repositório do site pessoal de currículo e portfólio, construído com **React**, **TypeScript**, **Vite** e **Tailwind CSS**, e publicado automaticamente no **GitHub Pages**.

---

## 📁 Estrutura do Projeto

Abaixo está a organização das pastas e arquivos principais do projeto:

```text
freitasamanda.github.io/
├── .github/
│   └── workflows/
│       └── deploy.yml          # Robô do GitHub que publica o site automaticamente
├── public/
│   └── assets/                 # Imagens, certificados e arquivos estáticos do site
│       ├── aistudio/           # Imagens de projetos do Google AI Studio
│       ├── certificates/       # Certificados em PDF ou imagem
│       └── portfolio/          # Imagens dos cards de projetos do portfólio
├── src/
│   ├── components/             # Blocos visuais (seções) da página
│   │   ├── AboutSection.tsx    # Seção "Sobre mim" e habilidades
│   │   ├── ContactFooter.tsx   # Rodapé com links de contato e redes sociais
│   │   ├── ExperienceSection.tsx # Seção de experiências profissionais e acadêmicas
│   │   ├── Header.tsx          # Barra de navegação no topo da página
│   │   ├── HeroSection.tsx     # Primeira tela (apresentação e destaques)
│   │   ├── OrganicShapes.tsx   # Formas decorativas de fundo
│   │   ├── PortfolioSection.tsx # Grade de projetos com filtros por categoria
│   │   └── PublicationsSection.tsx # Lista de artigos, congressos e ensaios
│   ├── data/
│   │   └── portfolioData.ts    # ⭐ ARQUIVO PRINCIPAL DE CONTEÚDO (textos, links, projetos)
│   ├── App.tsx                 # Junta todas as seções na ordem em que aparecem
│   ├── index.css               # Estilos globais, fontes e cores do site
│   └── main.tsx                # Ponto de entrada que inicia o React
├── index.html                  # Estrutura HTML base (título da aba, favicon, etc.)
├── package.json                # Lista de bibliotecas e comandos do projeto
├── tsconfig.json               # Configurações do TypeScript
└── vite.config.ts              # Configurações do Vite (ferramenta que gera o site)
```

> **Nota:** A pasta `dist/` é gerada automaticamente quando o site é compilado para publicação. Você **não** precisa editar nada dentro dela manualmente.

---

## 📄 O que cada arquivo importante faz

- **`src/data/portfolioData.ts`**: É o "coração" do conteúdo do site. Quase tudo o que você lê na página (destaques iniciais, experiências, projetos do portfólio, publicações, habilidades) está guardado aqui em formato de listas e objetos.
- **`public/assets/`**: Guarda todas as mídias (fotos, logos, certificados). Tudo o que está dentro de `public/` pode ser acessado diretamente pelo navegador usando o caminho `/assets/...`.
- **`src/components/*.tsx`**: Cada arquivo aqui cuida apenas da aparência e do funcionamento de uma parte específica da página (por exemplo, `Header.tsx` cuida do menu superior; `PortfolioSection.tsx` cuida dos filtros e cards de projetos).
- **`src/App.tsx`**: É o arquivo que organiza a página inteira, chamando um componente embaixo do outro.
- **`.github/workflows/deploy.yml`**: Arquivo de automação (GitHub Actions). Sempre que você envia alterações para a branch `main` no GitHub, ele instala as dependências, gera a versão final do site (`npm run build`) e atualiza o endereço `https://freitasamanda.github.io` sozinho.

---

## 🛠️ Passo a passo: Como atualizar informações novas

Na maioria das vezes, você só vai precisar mexer no arquivo `src/data/portfolioData.ts` e, se houver imagens ou PDFs novos, colocá-los na pasta `public/assets/`.

### Passo 1: Adicionar imagens ou certificados (se necessário)
1. Copie a imagem (`.png`, `.jpg`, `.webp`) ou documento (`.pdf`) para a subpasta adequada dentro de `public/assets/`:
   - Projetos do portfólio → `public/assets/portfolio/`
   - Certificados → `public/assets/certificates/`
2. Dê preferência a nomes simples, sem espaços ou acentos (ex: `meu-novo-projeto.png`).

### Passo 2: Editar textos, projetos, experiências ou publicações
1. Abra o arquivo `src/data/portfolioData.ts`.
2. Encontre a lista correspondente ao que você quer atualizar:
   - **`HERO_HIGHLIGHTS`**: Os números e frases de destaque logo no início do site.
   - **`CAPABILITIES` / `SKILL_GROUPS`**: Suas áreas de atuação e lista de habilidades.
   - **`EXPERIENCES`** (ou lista de experiências): Cargos, empresas, períodos, descrições e links de certificados.
   - **`PORTFOLIO_PROJECTS`**: Cards do portfólio. Para adicionar um projeto novo, copie um bloco existente `{ ... }`, cole na lista e altere `id`, `title`, `year`, `summary`, `description`, `tags`, `image` (ex: `'/assets/portfolio/meu-novo-projeto.png'`) e `href`.
   - **`PUBLICATIONS`**: Artigos, participações em congressos e ensaios.
3. Salve o arquivo (`Ctrl + S`).

### Passo 3: Testar no seu computador antes de publicar
Antes de enviar para o GitHub, vale a pena abrir o site localmente para garantir que não houve nenhum erro de digitação no código:

1. Abra o terminal na pasta do projeto.
2. Se for a primeira vez rodando neste computador, instale as dependências:
   ```bash
   npm install
   ```
3. Inicie o servidor local de desenvolvimento:
   ```bash
   npm run dev
   ```
4. O terminal vai mostrar um endereço (geralmente `http://localhost:3000`). Abra esse link no navegador e confira se suas alterações apareceram corretamente.
5. Para encerrar o servidor no terminal, pressione `Ctrl + C`.

### Passo 4: Publicar as alterações no ar (GitHub Pages)
Depois de conferir que está tudo certo localmente, envie as mudanças para o GitHub:

1. No terminal, adicione os arquivos modificados:
   ```bash
   git add .
   ```
2. Crie um registro (commit) explicando o que foi atualizado:
   ```bash
   git commit -m "Atualiza informações do portfólio"
   ```
3. Envie para o GitHub:
   ```bash
   git push origin main
   ```

Pronto! Em cerca de 1 a 2 minutos, o GitHub Actions (`.github/workflows/deploy.yml`) vai terminar de construir e publicar a nova versão do site automaticamente.
