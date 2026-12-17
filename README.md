# Tempero de Casa — demonstração de cardápio digital
Site estático responsivo, criado para portfólio. Marca e preços fictícios. Foto ilustrativa gerada por IA.

## Abrir
Abra index.html (modo demonstração) ou publique a pasta raiz em GitHub Pages/Cloudflare Pages, sem comando de build e sem framework.
O botão “Simular atualização do cardápio”, no rodapé, altera o prato, preços e disponibilidade na página. O botão de pedido gera a mensagem e abre o WhatsApp; nenhum pedido é enviado automaticamente.
Não foi colocado um número de terceiros: a demonstração permite escolher o destinatário no WhatsApp.

## Integração Google Sheets
Planilha criada para este projeto:
https://docs.google.com/spreadsheets/d/1z-sxdV2iSiv4qNotzPThJ7zETRDOHmMmCIMkVefdDro/edit

Os campos editáveis estão destacados em amarelo. Não altere a estrutura: B6:D8 = tamanho, preço numérico, disponibilidade (Sim/Não); B11:C11 = prato e descrição.
1. A planilha é privada por padrão. Para ativar o cardápio público, permita leitura a qualquer pessoa com o link **somente nessa planilha de demonstração**, sem informações privadas. Mantenha a edição restrita.
2. Em index.html, altere CONFIG.live para true. Substitua sheetId/sheetName se fizer uma cópia.
3. Informe o WhatsApp comercial no CONFIG.whatsapp, com DDI e DDD, somente dígitos.
4. Recarregue o site e confirme que o status mostra sincronização. Altere um preço na planilha, aguarde o Google disponibilizar a alteração e recarregue. A integração usa o endpoint público Google Visualization e pode sofrer cache/limites. Se não houver leitura ou os dados forem inválidos, o site bloqueia pedidos e exibe aviso.
5. Para o cliente final, troque marca, foto, número e descrição e remova o aviso de demonstração. Não compartilhe planilhas que contenham dados pessoais ou pedidos.

A leitura pública da planilha e a sincronização ao vivo precisam ser habilitadas e verificadas antes de usar em produção.
