# Minha Estante

PWA estática em português para organizar livros, acompanhar leituras e importar dados do Kindle sem armazenar credenciais da Amazon.

## Recursos

- Resumo visual mensal e anual.
- Abas de livros lidos, não lidos, lendo e todos.
- Busca por título, autor e ISBN-10/ISBN-13 com várias opções.
- Catálogos Google Books e Open Library, com fontes alternativas para ISBN.
- Datas de início e término, duração calculada e sessões de leitura.
- Classificação Digital / Kindle ou Físico.
- Metas de livros e páginas.
- Notas, destaques, avaliações e resumos visuais.
- Importação de CSV, caderno HTML do Kindle e `My Clippings.txt`.
- Backup e restauração local.
- Instalação como PWA no celular.

## Executar localmente

O projeto não precisa de build nem de dependências Node. Para testar com um servidor HTTP:

```bash
python3 -m http.server 4173
```

Depois abra `http://localhost:4173`.

## GitHub Pages

O workflow em `.github/workflows/deploy-pages.yml` publica automaticamente a raiz do projeto no GitHub Pages após um push na branch `main`.

No GitHub, abra **Settings > Pages**, selecione **GitHub Actions** como origem e faça o primeiro push. O workflow configura o restante. Como os dados ficam no navegador, cada endereço e dispositivo mantém seu próprio backup local.

## Netlify

O projeto também pode ser publicado por deploy manual ou conectado ao repositório. Use a raiz deste projeto como diretório de publicação. O arquivo `_headers` mantém o manifesto e o service worker com os tipos e cache adequados.

## Kindle

O Kindle não oferece uma API pública documentada para um aplicativo externo ler diretamente a biblioteca e o progresso. Este projeto não solicita senha da Amazon. Use a aba **Importar** com um CSV, o caderno HTML de anotações ou `My Clippings.txt`.

## Privacidade

A biblioteca, as metas e as notas ficam no `localStorage` do navegador. O aplicativo consulta catálogos públicos somente quando o usuário busca um livro ou uma sinopse. Faça backup antes de limpar os dados do navegador.

## Licença

Este projeto é distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
