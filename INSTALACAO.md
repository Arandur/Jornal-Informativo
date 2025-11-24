# 📦 Guia de Instalação e Execução

## 🎯 Objetivo

Este guia fornece instruções passo a passo para executar o projeto **Jornal Informativo** em seu computador.

---

## ✅ Pré-requisitos

Você apenas precisa de:

- ✅ Um navegador web (Chrome, Firefox, Safari, Edge)
- ✅ Um editor de texto ou IDE (opcional: VS Code)
- ✅ Git (opcional, apenas se quiser clonar do GitHub)

**Nenhuma instalação complexa necessária!**

---

## 🚀 Método 1: Execução Direta (Recomendado para Iniciantes)

### Passo 1: Obter os Arquivos

**Opção A - Clonar do GitHub:**
```bash
git clone https://github.com/seu-usuario/jornal-informativo.git
cd jornal-informativo
```

**Opção B - Baixar ZIP:**
1. Acesse: https://github.com/seu-usuario/jornal-informativo
2. Clique em "Code" → "Download ZIP"
3. Extraia a pasta
4. Abra a pasta `jornal-informativo`

### Passo 2: Abrir o Arquivo

**Windows:**
1. Localize `index.html` na pasta
2. Clique 2x no arquivo
3. Seu navegador padrão abrirá automaticamente

**Mac:**
1. Localize `index.html` na pasta
2. Clique 2x no arquivo
3. Safari (ou navegador padrão) abrirá

**Linux:**
1. Localize `index.html` na pasta
2. Clique 2x ou `chmod +x index.html && ./index.html`

### ✨ Pronto!

O jornal está funcionando! Você verá:
- Header com logo e navegação
- Barra de busca
- Feed de 8 notícias reais
- Painel lateral com categorias

---

## 🔥 Método 2: Execução com Live Server (Para Desenvolvimento)

### Por que usar Live Server?

- 🔄 Recarregamento automático ao salvar
- 🐛 Melhor para depuração
- 📱 Simula melhor servidor real
- 🎯 Perfeito para desenvolvimento

### Instalação (Windows/Mac/Linux)

#### Passo 1: Instalar VS Code

1. Acesse: https://code.visualstudio.com
2. Clique em "Download"
3. Instale a versão para seu sistema
4. Abra o VS Code

#### Passo 2: Instalar Live Server Extension

1. No VS Code, clique em **Extensions** (ícone no lado esquerdo)
   - Ou pressione `Ctrl+Shift+X`

2. Na barra de busca, digite: `Live Server`

3. Clique no primeiro resultado (por Ritwick Dey)

4. Clique em **Install** (azul)

5. Aguarde a instalação completar

#### Passo 3: Iniciar o Servidor

1. No VS Code, abra a pasta `jornal-informativo`
   - `File` → `Open Folder` → selecione a pasta

2. No explorer à esquerda, clique com **botão direito** em `index.html`

3. Selecione **"Open with Live Server"**

4. Seu navegador abrirá automaticamente em `http://localhost:5500`

#### Passo 4: Usar Live Server

- **Para parar:** Clique em "Port 5500" na barra inferior do VS Code e selecione "Stop"
- **Recarregar automático:** Qualquer mudança em `index.html` recarrega a página
- **Editar ao vivo:** Modifique cores, textos e veja as mudanças em tempo real

---

## 🐍 Método 3: Execução com Python (Alternativa Rápida)

Ideal se você já tem Python instalado e quer um servidor mais simples.

### Windows

1. Abra o **Prompt de Comando** (cmd):
   - Pressione `Win + R`
   - Digite `cmd`
   - Pressione Enter

2. Navegue até a pasta do projeto:
   ```bash
   cd C:\caminho\para\jornal-informativo
   ```

3. Inicie o servidor:
   ```bash
   python -m http.server 8000
   ```

4. Abra seu navegador e acesse:
   ```
   http://localhost:8000
   ```

5. Para parar, pressione `Ctrl + C` no terminal

### Mac/Linux

1. Abra o **Terminal**

2. Navegue até a pasta do projeto:
   ```bash
   cd ~/caminho/para/jornal-informativo
   ```

3. Inicie o servidor:
   ```bash
   python3 -m http.server 8000
   ```

4. Abra seu navegador e acesse:
   ```
   http://localhost:8000
   ```

5. Para parar, pressione `Ctrl + C` no terminal

---

## 📁 Estrutura de Arquivos

Após clonar/baixar, sua pasta deve ter:

```
jornal-informativo/
├── index.html          ← Arquivo principal (abra este!)
├── README.md           ← Documentação
├── INSTALACAO.md       ← Este arquivo
└── .gitignore          ← Arquivo Git (ignore)
```

**Arquivo importante:** `index.html` contém todo o código (HTML, CSS, JavaScript)

---

## 🧪 Testando a Aplicação

### Verificar se está funcionando:

1. ✅ Você consegue ver o header com logo "📰 Jornal Informativo"?
2. ✅ Você consegue buscar notícias na barra de pesquisa?
3. ✅ Você consegue clicar em categorias à direita?
4. ✅ Você consegue clicar em "Leia Mais" e ver o artigo completo?

Se sim, **tudo está funcionando perfeitamente!** 🎉

---

## 🐛 Solução de Problemas

### Problema 1: "O arquivo não abre"

**Solução:**
- Tente clicar com botão direito → "Abrir com" → selecione seu navegador
- Ou arraste o arquivo para a janela do navegador aberto

### Problema 2: "Erro ao usar Live Server"

**Solução:**
- Certifique-se de ter instalado a extensão corretamente
- Reinicie o VS Code
- Tente no terminal: `npm install -g http-server` (alternativa)

### Problema 3: "Porta 8000/5500 já está em uso"

**Solução (Python):**
```bash
python -m http.server 8001  # Use porta diferente
```

**Solução (Live Server):**
- Feche outras abas/programas usando a porta
- Ou use uma porta diferente

### Problema 4: "Python não reconhecido"

**Solução (Windows):**
- Tente: `py -m http.server 8000` (em vez de `python`)
- Ou instale Python de novo marcando "Add Python to PATH"

### Problema 5: "Não vejo as notícias"

**Solução:**
- Limpe o cache do navegador (`Ctrl+Shift+Del`)
- Tente em modo privado (`Ctrl+Shift+P`)
- Recarregue (`F5` ou `Ctrl+R`)

---

## 🌐 Próximos Passos

### Entender o Código

1. Abra `index.html` em um editor de texto
2. Procure por:
   - `<style>` - CSS (aparência)
   - `<script>` - JavaScript (funcionalidade)
   - `const newsData = [` - Dados das notícias

### Adicionar Novas Notícias

1. Procure por `const newsData = [`
2. Copie um objeto de notícia existente
3. Modifique `title`, `excerpt`, `category`, `date`, `fullContent`
4. Salve o arquivo
5. Recarregue o navegador

### Alterar Cores

1. Procure por `:root {`
2. Modifique os valores após `--color-`:
   ```css
   --color-primary: #seu-novo-cor;
   ```

---

## 📚 Recursos Adicionais

- **MDN Web Docs**: https://developer.mozilla.org
- **W3Schools**: https://www.w3schools.com
- **GitHub Docs**: https://docs.github.com
- **VS Code Help**: https://code.visualstudio.com/docs

---

## ❓ Perguntas Frequentes

**P: Preciso de internet?**
R: Não! Tudo funciona offline. Internet é opcional.

**P: Qual navegador usar?**
R: Qualquer um! Chrome, Firefox, Safari, Edge. Todos funcionam.

**P: Posso modificar o código?**
R: Sim! Abra em um editor de texto e mude à vontade.

**P: Como publico meu jornal?**
R: Veja o README.md para opções (GitHub Pages, Netlify, etc.)

**P: Preciso saber programar?**
R: Não! Mas se quiser aprender, é um ótimo projeto para começar.

---

## 🎓 O que você aprendeu

Ao executar este projeto, você exercitou:

✅ Git e GitHub  
✅ HTML5  
✅ CSS3 (Flexbox, Grid)  
✅ JavaScript (Vanilla)  
✅ Arrays e Objetos  
✅ DOM Manipulation  
✅ Event Listeners  
✅ Deploy e Hospedagem  

---

**Parabéns! Agora você tem um jornal funcional rodando localmente!** 🚀

Para suporte, abra uma issue no repositório GitHub.