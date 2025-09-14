<<<<<<< HEAD
# Meu-curriculo-atualizado
=======
# Currículo Online — Jonathan Lucas

Site estático simples (HTML/CSS/JS) para divulgar o currículo e projetos.

## Prévia local

Abra o arquivo `index.html` no navegador ou sirva com um servidor estático.

```bash
# opção 1: Python 3
python3 -m http.server 8080
# acesse http://localhost:8080

# opção 2: Node (npx)
npx serve . --listen 8080 --single --yes
```

## Publicar no GitHub Pages

1. Crie um repositório no GitHub, por exemplo `jonathan-curriculo`.
2. No seu computador, dentro desta pasta, inicialize e empurre o código:
   ```bash
   git init
   git branch -M main
   git remote add origin git@github.com:SEU_USUARIO/jonathan-curriculo.git
   git add .
   git commit -m "feat: currículo inicial"
   git push -u origin main
   ```
3. No GitHub, vá em Settings → Pages e verifique se a Source está como "GitHub Actions".
4. Acesse a aba Actions, abra o workflow "Deploy to GitHub Pages" e aguarde finalizar.
5. O site ficará disponível em `https://SEU_USUARIO.github.io/jonathan-curriculo/`.

Observações:
- O workflow já está configurado em `.github/workflows/pages.yml`.
- O arquivo `.nojekyll` garante que pastas iniciadas com `_` sejam servidas corretamente.

## Personalização
- Edite `index.html` com seu nome, cargo, contatos e conteúdo das seções.
- Ajuste cores em `styles.css` (variáveis `:root`).
- O botão "Baixar PDF" usa `window.print()` para gerar PDF via impressão.

## Licença
Uso pessoal. Copie e adapte à vontade.

>>>>>>> c2c2ced (feat: currículo inicial)
