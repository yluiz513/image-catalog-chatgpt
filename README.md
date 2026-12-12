# Acervo Aberto

Catálogo estático de imagens públicas, com uma página para navegação e um arquivo JSON simples para que assistentes como o ChatGPT encontrem links diretos para as imagens.

## Acessos

Depois de habilitar o GitHub Pages, a página estará em `https://yluiz513.github.io/image-catalog-chatgpt/` e o catálogo em `https://yluiz513.github.io/image-catalog-chatgpt/images.json`. O `llms.txt` descreve os dados para ferramentas de IA.

## Adicionar ou editar imagens

Edite `images.json` e acrescente objetos com os campos abaixo. `url` deve ser um link público e direto para a imagem; `source` deve apontar para a página de origem. Use apenas imagens que você tem direito de compartilhar e confira os termos da licença.

```json
{
  "id": "identificador-unico",
  "title": "Título descritivo",
  "description": "Descrição breve para acessibilidade e busca.",
  "category": "Natureza",
  "url": "https://exemplo.com/imagem.jpg",
  "source": "https://exemplo.com/pagina-da-imagem",
  "author": "Nome do autor",
  "license": "Licença"
}
```

As imagens de demonstração são entregues pelo Unsplash. O catálogo não hospeda arquivos enviados; ele indexa links públicos para imagens externas.

## Publicação

O workflow em `.github/workflows/pages.yml` publica o site no GitHub Pages a cada atualização da branch `main`. No repositório, confirme em **Settings → Pages** que a origem está configurada como **GitHub Actions**. Todos os arquivos e links publicados ficam acessíveis publicamente.
