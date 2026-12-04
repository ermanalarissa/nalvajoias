# JoiasPro

PWA para controle de estoque, vendas, clientes, fotos e sincronização de joias.

## Versão
v0.15

## Senha inicial
- Usuário: **Administrador**
- Senha: **1999**

## Principais funções
- Cadastro de joias com foto, referência, categoria, estoque, data de entrada, peso em ouro, preço de compra, preço de venda, status e observações.
- Categorias na tela inicial: correntaria, pulseiras, brincos, argolas, pingentes, anéis, escapulários e alianças.
- Tela inicial sem dashboard e sem exibição de custo de compra.
- Clique na categoria para filtrar; clique novamente para desmarcar.
- Clientes com nome completo, WhatsApp, cidade, UF e endereço de entrega.
- Registro de venda e reserva.
- Envio de joia pelo WhatsApp com texto de especificação e geração de imagem/cartão da peça.
- Painel de resultados com seleção de mês, vendas do mês, valor em estoque, custo, margem, ticket médio, giro, gráficos, top clientes, itens mais vendidos e resumo por categoria.
- Temas visuais pré-definidos para loja de joias.
- Backup local em JSON, importação aditiva da planilha de estoque anexada, exportação CSV e sincronização por Google Apps Script.
- Fotos comprimidas com fundo branco para evitar PNG transparente com fundo preto.

## Como usar no GitHub Pages
1. Envie todos os arquivos deste pacote para um repositório.
2. Ative o GitHub Pages apontando para a branch principal.
3. Acesse o link publicado no celular ou computador.

## Sincronização
1. Crie um projeto no Google Apps Script.
2. Cole o conteúdo de `backend-google-apps-script.gs`.
3. Publique como Web App.
4. Copie a URL `/exec` e cole no app em **Configurações > Avançado > URL do back-end**.

Para a v0.15, o administrador pode importar a planilha `Estoque_joias.xlsx` anexada ao app em **Configurações > Avançado**. A importação é aditiva, idempotente e não sobrescreve peças existentes; as linhas da aba Fotos que continham apenas nomes de arquivos não substituem imagens. A Bruna pode escolher, no registro de venda, se a responsável foi ela ou a Caline. A Caline continua limitada às próprias vendas. O app também repara automaticamente o acesso da Bruna em bancos antigos que não persistiram o perfil. A senha temporária é `1234` e a troca é obrigatória no primeiro acesso. Um aparelho novo baixa o estoque completo antes de enviar qualquer alteração local, e o botão “Puxar nuvem” sempre faz a mesclagem completa. A atualização forçada funciona no navegador e no modo PWA do Android mesmo quando o Service Worker ou a Cache API estiverem indisponíveis. O catálogo é mesclado para todos os perfis no login e também quando há alterações mesmo que a revisão da nuvem não tenha mudado. O Apps Script desta versão identifica o back-end como v0.14, preserva os campos existentes ao receber um registro parcial e mantém as linhas importadas da planilha. Depois de atualizar este arquivo, é necessário criar uma nova versão da implantação do Web App no Google Apps Script. A sincronização usa `LockService`, merge por registro, horário do servidor Google e deltas de estoque para permitir alterações simultâneas em aparelhos diferentes sem substituir dados recentes. O custo usa gramas × índice × fator do dia, com imposto opcional e taxa de maquineta registrada por peça. A versão também inclui o controle sincronizado de leads.

## Observação sobre WhatsApp
O envio direto de texto usa `wa.me`. Para imagem, o WhatsApp não permite que uma PWA anexe mídia automaticamente em uma conversa específica por número. O app gera o card, copia o texto e abre a conversa do número informado para anexar o card manualmente.

## Versão 0.6
- Capa do aplicativo com as fotos reais da loja, carrossel automático e miniaturas navegáveis.
- Quadro financeiro para calcular custo com gramas, índice, fator do dia e incidência de imposto.
- Custos em aberto podem ser pagos depois; ao marcar o pagamento, o custo fica fixo para o cálculo do lucro.
- Aba financeira administrativa com visão de custos em aberto e custos já fixados.

## Versão 0.5
- Perfis de Administrador e Vendedora, com painel mensal individual e sem exibição de custo para a vendedora.
- Cadastro de várias vendedoras, cada uma com nome, senha e acesso individual ao próprio painel mensal.
- Controle de leads com responsável, status, próximo contato, observações e exportação para planilha CSV.
- A colaboradora Bruna é criada automaticamente como vendedora com senha temporária `1234` e troca obrigatória no primeiro acesso.
- Cada venda registra o vendedor, cliente e baixa de estoque automaticamente.
- Pedido de envio em PDF com formulário bege/branco, logo da loja, CPF, e-mail, endereço completo, peça, subtotal, frete, total, pagamento, status e modalidade PAC/Sedex.
- Envio do pedido por e-mail/compartilhamento e aviso de rastreio por WhatsApp e e-mail quando o código é salvo.
- Acompanhamento com lista de espera, pedidos em fabricação e agenda de anotações compartilhada entre os aparelhos.
- Painel administrativo de vendas com filtro por vendedora e mês.
- Merge por registro no Google Apps Script, com `LockService`, relógio do servidor Google e delta de estoque para vendas simultâneas.
- Clientes VIP marcados e ranking de clientes que mais compram.
