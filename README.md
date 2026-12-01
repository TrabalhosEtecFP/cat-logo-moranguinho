## Catálogo Moranguinho

Site estático da Moranguinho Bolos & Doces, com painel de edição em `admin/`.

### Publicação

O workflow `.github/workflows/pages.yml` publica a branch `main` no GitHub Pages após cada envio. No GitHub, abra **Settings > Pages** e selecione **GitHub Actions** como fonte de publicação. Depois, o endereço do catálogo aparece nessa tela e nas execuções do workflow.

O site usa caminhos relativos, então funciona no endereço de projeto do GitHub Pages. Para editar, acesse o painel pelo título (cinco cliques) ou acrescente `#editar` ao endereço. Na primeira configuração, crie a senha do painel e baixe `admin-config.js` para a raiz do repositório.

Para permitir que o painel publique alterações diretamente, configure-o com o proprietário `TrabalhosEtecFP`, o repositório `cat-logo-moranguinho` e a branch `main`. Use um token Fine-grained com acesso somente a este repositório e permissão **Contents: Read and write**.

O painel salva o token no navegador. Não use essa opção em computadores compartilhados.