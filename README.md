# 📰 Jornal Informativo

Um jornal digital interativo com notícias em tempo real, desenvolvido com HTML, CSS e JavaScript puro.

## 🎯 Características

- ✅ Feed de notícias em tempo real
- ✅ Busca funcional por título e conteúdo
- ✅ Filtro por categorias (Política, Meio Ambiente, Internacional, Direitos Humanos)
- ✅ Visualização completa de artigos em modal
- ✅ Design responsivo (mobile e desktop)
- ✅ Interface intuitiva e moderna
- ✅ Sem dependências externas (vanilla JavaScript)

## 📁 Estrutura do Projeto

```
jornal-informativo/
├── README.md                 # Este arquivo
├── INSTALACAO.md            # Guia de instalação
├── index.html               # Arquivo principal
├── assets/
│   ├── css/
│   │   └── styles.css       # Estilos (opcional - futura separação)
│   ├── js/
│   │   └── app.js           # Scripts (opcional - futura separação)
│   └── images/              # Imagens (futuro)
├── data/
│   └── noticias.json        # Dados das notícias (futuro)
└── .gitignore               # Arquivos ignorados pelo Git
```

## 🚀 Início Rápido

### Opção 1: Abrir Localmente (Mais Simples)

1. **Clone ou baixe o repositório**
   ```bash
   git clone https://github.com/seu-usuario/jornal-informativo.git
   cd jornal-informativo
   ```

2. **Abra o arquivo `index.html`**
   - Clique 2x em `index.html` no Windows/Mac
   - Ou arraste para o navegador
   - Ou clique com botão direito → "Abrir com" → seu navegador

3. **Pronto!** O jornal está rodando localmente

### Opção 2: Com Live Server (Desenvolvimento)

#### Windows/Mac/Linux

1. **Instale o VS Code**
   - Baixe em: https://code.visualstudio.com

2. **Instale a extensão Live Server**
   - Abra VS Code
   - Vá para Extensions (Ctrl+Shift+X)
   - Busque por "Live Server"
   - Clique em "Install"

3. **Inicie o servidor**
   - Abra a pasta `jornal-informativo` no VS Code
   - Clique com botão direito em `index.html`
   - Selecione "Open with Live Server"
   - O navegador abrirá automaticamente em `http://localhost:5500`

4. **Qualquer mudança no código recarrega automaticamente**

### Opção 3: Com Python (Alternativa Simples)

#### Windows
```bash
python -m http.server 8000
# Abra http://localhost:8000 no navegador
```

#### Mac/Linux
```bash
python3 -m http.server 8000
# Abra http://localhost:8000 no navegador
```

## 📖 Como Usar

### Buscar Notícias
1. Digite um termo na barra de busca
2. Clique em "Pesquisar" ou pressione Enter

### Filtrar por Categoria
1. No painel lateral direito, clique em uma categoria
2. Ou clique em "Ver Tudo" para restaurar

### Ler Artigo Completo
1. Clique em "Leia Mais →" em qualquer notícia
2. Uma janela com o artigo completo se abre
3. Feche clicando em ×, pressione ESC, ou clique fora

## 🛠️ Desenvolvimento

### Adicionar Novas Notícias

Abra `index.html` e localize o array `newsData`:

```javascript
const newsData = [
    {
        id: 9,
        title: "Seu Título Aqui",
        excerpt: "Resumo da notícia...",
        category: "política", // ou "meio-ambiente", "internacional", "direitos"
        date: "23 de nov, 2025",
        fullContent: "Conteúdo completo do artigo..."
    },
    // ... mais notícias
];
```

### Alterar Cores

Abra `index.html` e modifique as variáveis CSS:

```css
:root {
    --color-primary: #1a5f7a;      /* Cor principal */
    --color-secondary: #f0f4f8;    /* Cor secundária */
    --color-text: #1f2937;         /* Cor do texto */
    --color-border: #e5e7eb;       /* Cor das bordas */
    --color-hover: #0d3d52;        /* Cor ao passar */
}
```

## 🌐 Deployment (Publicar Online)

### GitHub Pages (Gratuito)

1. **Crie uma conta em GitHub** (https://github.com)

2. **Crie um novo repositório**
   - Nome: `jornal-informativo`
   - Marque "Public"

3. **Suba os arquivos**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/seu-usuario/jornal-informativo.git
   git push -u origin main
   ```

4. **Ative GitHub Pages**
   - Vá para Settings → Pages
   - Source: Branch `main`
   - Salve
   - Seu site estará em: `https://seu-usuario.github.io/jornal-informativo`

### Outras Opções

- **Netlify**: https://netlify.com (drag & drop dos arquivos)
- **Vercel**: https://vercel.com
- **000webhost**: https://000webhost.com (com cPanel)

## 📱 Responsividade

O projeto foi testado em:
- ✅ Desktop (1920px, 1366px, 1024px)
- ✅ Tablet (768px, 810px)
- ✅ Mobile (375px, 480px, 568px)

## 🔧 Requisitos

- Um navegador moderno (Chrome, Firefox, Safari, Edge)
- Nenhuma dependência ou instalação
- Acesso à internet para carregar fontes (opcional)

## 📝 Futuras Melhorias

- [ ] Backend com Node.js/Express
- [ ] Banco de dados MongoDB
- [ ] Sistema de comentários
- [ ] Autenticação de usuários
- [ ] Painel administrativo para gerenciar notícias
- [ ] Integração com APIs de notícias reais
- [ ] Sistema de categorias dinâmicas
- [ ] Newsletter por email

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para detalhes.

## 🤝 Contribuições

Contribuições são bem-vindas! Para mudanças maiores, abra uma issue primeiro.

## 📧 Contato

Dúvidas? Abra uma issue no repositório ou entre em contato.

---

**Desenvolvido com ❤️ para aprendizado em Engenharia de Software**