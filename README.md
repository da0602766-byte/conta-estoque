# Conta Estoque

PWA independente e gratuito de contagem pessoal. Sem login, servidor ou dependências externas. O catálogo, rascunhos e histórico ficam no armazenamento local do navegador. Nenhuma quantidade real é pré-preenchida.

## Publicar no GitHub Pages

1. Crie um repositório público dedicado ao aplicativo.
2. Envie os arquivos desta pasta para a raiz da branch main (incluindo os ícones PNG e .nojekyll).
3. Em Settings → Pages, escolha Deploy from a branch → main → / (root) → Save.
4. Abra o endereço HTTPS exibido pelo GitHub Pages. No Chrome Android, use o menu e escolha Instalar app ou Adicionar à tela inicial.

O aplicativo fica disponível offline após o primeiro acesso completo. O armazenamento é local por navegador/origem: apagar dados do navegador ou trocar de aparelho pode perder catálogo e histórico. Copie relatórios importantes para o WhatsApp.

## Uso

- Cadastre produtos e selecione as medidas específicas de cada um (ou adicione medidas personalizadas).
- Inicie uma contagem e selecione os produtos salvos ou sugestões.
- Conte item por item. Use o teclado numérico ou os botões + e −. Para itens zerados, use Sem estoque.
- Pause e retome a contagem. Edite, pule ou remova itens na lista da contagem. Ao editar o catálogo, contagens anteriores são preservadas.
- Confira, finalize, copie ou abra a mensagem no WhatsApp. O envio é sempre realizado por você.

## Importação de listas e anulação

- Use **Importar lista de produtos** na tela inicial ou no catálogo. Cole o texto de uma lista, confira as categorias e medidas sugeridas, configure os itens e salve. Também é possível importar durante uma contagem. As quantidades da lista são usadas somente como pistas de medidas, nunca como estoque confirmado.
- Quando não tiver certeza de que um produto existe, toque em **Anular / Não tenho certeza**. O relatório indicará que o produto foi anulado e não confirmado. Você pode reabrir esse produto antes de finalizar e informar a quantidade real.

- Listas do WhatsApp podem incluir uma data e título no início, seções em negrito com ou sem dois-pontos e produtos com dois-pontos ao final. Cada seção tem sua própria contagem no relatório. Repetições são eliminadas somente dentro da mesma categoria; o mesmo nome em categorias distintas permanece separado. A ordem original das seções é preservada.

## Contagem rápida e embalagens abertas

- Em **Produtos por tela**, escolha 1×1, 2×2, 3×3, 4×4, 5×5 ou 6×6 para mostrar de um a seis produtos independentes por etapa. A preferência é salva no navegador e pode ser alterada a qualquer momento. Os botões + e − voltam a somar/retirar uma unidade.
- Os atalhos +5, +10, +15, +20 e +25 somam exatamente esse valor ao campo correspondente, em qualquer modo de quantidade de produtos por tela.
- Use **Abertos (Ab)** para registrar embalagens abertas separadamente das quantidades fechadas. Adicione frações pelos botões ou escreva, por exemplo, `1Ab, ½ Ab, ⅓Ab`. Frações repetidas mantêm o número de embalagens; duas metades aparecem como 2 × ½ Ab. Itens com somente embalagens abertas podem ser confirmados normalmente.
- Os relatórios permanecem compatíveis com as contagens salvas anteriormente. A importação de texto reconhece as anotações Ab como quantidades, sem incorporá-las ao estoque de uma nova contagem automaticamente.

## Organizar a sequência

- Nos produtos salvos e na revisão de uma importação, segure a alça de seis pontos e arraste um produto para cima ou para baixo dentro da sua categoria. A categoria é preservada.
- Em **Lista da contagem**, arraste produtos para qualquer posição, inclusive entre áreas, preservando todas as suas quantidades, status e categorias. A sequência é salva na contagem. Também é possível tocar na alça e escolher Mover para cima ou Mover para baixo.
- Ao avançar uma etapa com vários produtos, confira as quantidades de cada um ou indique sem estoque, anulado ou pulado individualmente.
