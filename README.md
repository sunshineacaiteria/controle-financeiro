# Controle Financeiro 1.2.6 — candidato a publicação
Substitua os arquivos na raiz do GitHub somente após testar com uma conta de teste. Inclua icon.svg e icon.png. O cliente OAuth e as 12 abas JSON existentes foram mantidos. Não é necessário recriar a planilha. Guarde a versão anterior para retorno.

Alterações: arquivamento de lançamentos, receitas e investimentos; pagamentos imediatos opcionais; recebimentos parciais; calendário com valores restantes; três cartões prioritários e favoritos; cores e vigência de vencimento dos cartões; personalização e identidade visual.

Limitações: não foi validado com OAuth real. O fechamento redistribui compras ainda não iniciadas com vencimento original automático; preserva faturas fechadas ou com histórico de pagamento, parcelas iniciadas, ajustes recorrentes e vencimentos manuais. O primeiro vencimento é sugerido e pode ser alterado manualmente. A prévia identifica as compras mantidas. A interface é uma adaptação das referências, não reprodução pixel a pixel. As tabelas largas podem ter rolagem interna. Teste a persistência e os estornos antes de usar dados reais. Não use simultaneamente em duas abas: não há trava transacional entre dispositivos. Não há suporte offline.

## V1.2.6.3
- Ajuste geral do tamanho, espaçamento e quebra de linha dos botões, ações em tabelas e janelas, desktop e celular.
- JavaScript financeiro mantido sem alterações.

## V1.2.6.4
- Forma de pagamento direta: Crédito substitui A pagar / boleto, mantendo a lógica de pendência.
- Espaçamento entre filtros, tabelas e indicadores.
- Arquivamento e reativação de qualquer categoria, preservando os vínculos históricos.

## V1.2.6.5
- Ações nas tabelas em linha única, com rolagem horizontal local no desktop e celular.
- Pix, débito e dinheiro: formulário simplificado para pagamentos únicos imediatos; preservação de registros históricos com condições diferentes.
- Forma de pagamento identificada nas tabelas de lançamentos e compras cadastradas.
- Mantida a rotina de pagamento automático e as regras financeiras existentes.
