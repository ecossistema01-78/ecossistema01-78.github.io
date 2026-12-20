# Arcanista Studio · páginas públicas

Só duas páginas estáticas (HTML/CSS), publicadas no GitHub Pages pra verificação do Google:

- `index.html`: página inicial do app
- `privacidade.html`: política de privacidade

Regras deste repositório:
- só entram `.html`, `.css`, `README.md` e imagens (`.png`, `.svg`, `.ico`): o pre-commit recusa qualquer outro arquivo;
- o Gitleaks roda em todo commit e bloqueia qualquer segredo;
- autor e quem commita: só o e-mail "noreply" do GitHub (`<ID>+<usuario>@users.noreply.github.com`); o pre-commit e o pre-push recusam qualquer outro;
- imagens: PNG sem metadados (texto, data, EXIF/GPS) e SVG sem script, evento ou link externo;
- antes de cada envio (`git push`), o pre-push mostra a lista de arquivos que vão subir e pede confirmação (sem terminal, não envia).
