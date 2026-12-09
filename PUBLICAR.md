# Minha Estante — versão pronta para publicação

A pasta contém uma PWA estática. Não há servidor, banco de dados ou senha armazenada. Os dados da biblioteca ficam no navegador do usuário e podem ser exportados pelo botão **Backup**.

## Publicar no Netlify

1. Abra o site no painel do Netlify.
2. Entre em **Deploys** e escolha **Deploy manually**.
3. Envie a pasta inteira, mantendo `index.html`, `sw.js`, `manifest.webmanifest`, `_headers` e os ícones no mesmo nível.
4. Abra o endereço em uma aba normal do Chrome ou Safari.
5. Se o celular mostrar a versão anterior, feche o app instalado, abra o endereço no navegador e recarregue uma vez. O cache foi atualizado para `estante-v5`.

Também é possível arrastar o arquivo ZIP desta entrega para a área de deploy manual do Netlify.

## Correções desta versão

A busca aceita nome do livro, ISBN ou autor. Cada busca apresenta opções para escolha antes de preencher o cadastro. ISBN-10 e ISBN-13 são normalizados, e a consulta combina Google Books, Open Library e BrasilAPI quando disponíveis. O Open Library funciona como fallback quando um provedor limita requisições.

A aba **Minha estante** agora mostra diretamente as seções **Lidos**, **Não lidos**, **Lendo** e **Todos**. A barra principal foi ajustada para caber em telas pequenas e não esconder o Resumo.

Livros em andamento têm data de início e data de término. Ao marcar como lido, o término é preenchido, o progresso vai para 100% e a duração entre as datas aparece no livro. Também é possível marcar cada livro como **Digital / Kindle** ou **Físico**.

Os recursos anteriores continuam disponíveis: painel mensal, metas, sessões de leitura, recaps anuais, notas, resumos visuais, importação de CSV/HTML/My Clippings e backups.

## Kindle

O Kindle não oferece uma API pública para que este aplicativo web leia diretamente a biblioteca e o progresso da conta. O app não pede nem armazena senha da Amazon. O fluxo compatível é exportar os dados no celular ou computador e importar o arquivo na aba **Importar**.

O código aceita CSV com título, autor, páginas, status e data; caderno de anotações HTML; e `My Clippings.txt`. Em uma futura versão com backend, um conector só deve ser criado se a Amazon disponibilizar uma autorização pública para esses dados.

## Próximas melhorias recomendadas

Conta opcional com sincronização entre celulares, importadores específicos para Goodreads/StoryGraph/Bookmory, OCR de trechos fotografados, exportação do recap como imagem, notificações locais e sincronização de arquivos com um serviço de nuvem escolhido pelo usuário.

As referências de produto usadas incluem o [Bookshelf Features](https://bookshelf.tcreations.app/features) e a [listagem do Bookshelf na App Store](https://apps.apple.com/us/app/bookshelf-reading-tracker/id6654913138). A documentação geral de desenvolvimento da Amazon está em [Amazon Developer](https://developer.amazon.com/docs/).
