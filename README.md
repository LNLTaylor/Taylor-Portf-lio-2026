# Taylor Soares | Dev-T

Site profissional de Taylor Soares, publicado em produção no GitHub Pages.

O projeto apresenta os trabalhos, certificados, serviços, produtos digitais e as iniciativas Dev-T e SIAFO. Também funciona como canal de contato comercial e como registro acadêmico de estudos e projetos.

**Site público:** https://lnltaylor.github.io/Taylor-Portf-lio-2026/

## Conteúdo gerenciado

O conteúdo é alimentado pelo Pages CMS a partir do repositório:

- Projetos e estudos de caso
- Galerias de imagens
- Anexos e links relacionados
- Serviços disponíveis, em produção e inativos
- Produtos digitais
- Certificados
- Currículo em PDF
- Informações da página Sobre

Painel: https://app.pagescms.org

## Estrutura técnica

- Astro 6
- TypeScript
- Astro Content Collections
- CSS responsivo
- GitHub Pages
- GitHub Actions

Os arquivos editáveis ficam em `src/content/`. O CMS usa `.pages.yml` para configurar os formulários de edição e `public/media/` para os arquivos publicados.

## Desenvolvimento

Requisitos: Node.js 22.12 ou superior.

```sh
npm install
npm run dev
npm run build
npm run preview
```

## Publicação

As alterações enviadas para `main` passam pelas verificações de conteúdo e tipo e são publicadas pelo workflow em `.github/workflows/deploy.yml`.

Conteúdo privado ou confidencial não deve ser enviado ao repositório. Arquivos locais, variáveis de ambiente, currículos alternativos e documentos não publicados devem permanecer fora do controle de versão.
