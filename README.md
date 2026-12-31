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

## V1.2.7 — Compras de terceiros
- Meus cartões → Compras de terceiros: responsável, cartão, parcelas únicas/parceladas/fixas, filtros e histórico.
- Recebimentos parciais, antecipados, quitação de parcelas, data real, forma, observação, edição e estorno. Antecipar/quitar distribui o valor pelas parcelas em ordem de vencimento; recorrências fixas somente até o mês selecionado.
- Fatura e limite integrais. Indicadores pessoais excluem terceiros; pagamentos de fatura parcialmente pagos são rateados proporcionalmente em centavos entre compras próprias e de terceiros. Saldo disponível considera o pagamento integral e reembolso efetivamente recebido. Projeção considera ambos os fluxos, em coluna separada, sem tratá-los como renda ou despesa pessoal.
- Mantidas as 12 abas do Google Sheets: responsável na compra existente e reembolsos em CONFIGURACOES (kind=thirdReceipt). Não há migração obrigatória.
- Compras com reembolsos ativos não podem ser alteradas/excluídas sem estornar os recebimentos; arquivar preserva o histórico. Faturas mistas com histórico de pagamento têm alterações de composição bloqueadas.
- Testar com conta de teste. Não voltar a versões anteriores após cadastrar terceiros: elas não conhecem a separação de valores. A integração real com Google e a aparência em dispositivos ainda requerem homologação.

## V1.2.7.1 — candidata a testes
- Faturas pessoais sem total integral; pagamento da visão pessoal direcionado à parte própria. Pagamentos integrais na aba Cartões continuam distribuídos entre os saldos. Histórico pessoal mostra a parcela pessoal. Pagamentos mistos podem ser corrigidos por estorno e novo registro.
- Empréstimos próprios e para terceiros em LANCAMENTOS (loan=true); entrada do empréstimo próprio registrada manualmente em Receitas. Para empréstimos de terceiros, o repasse inicial do principal não é registrado automaticamente; somente pagamentos ao banco e reembolsos são registrados nesta funcionalidade.
- Controle de terceiros centralizado, parcelas, previsão, WhatsApp com revisão pelo usuário. Recorrências sem término: cálculo até o maior entre mês selecionado e atual. Não há compartilhamento automático.
- Faturas ordenadas, vencimento/status/cores; calendário arredondado apenas na visualização; menu móvel com Mais.
- Testar com conta de teste, especialmente faturas mistas com pagamentos existentes, estornos, empréstimos, projeção e menu móvel. Não voltar a versões antigas após cadastrar empréstimos. Sem validação real OAuth ou visual nesta entrega.

## V1.2.7.3 — ordem do menu
Configurações é o último item de navegação no desktop e no menu Mais do celular. IDs das páginas e regras financeiras preservados.


### V1.2.7.3
- Navegação Fatura/Compras funcional na tela individual, com seleção destacada.
- Compras cadastradas de todos os meses, ações de edição, reajuste, arquivamento e exclusão.
- Ações de gerenciamento no Controle de terceiros; exclusões utilizam as proteções existentes.
- Exclusão de cartão acessível pelo menu; cartões com histórico só podem ser desativados.

### V1.2.7.4
- Nome do cartão e parcela referente ao mês selecionado nas compras (0/n antes do início; —/n se não houver parcela no mês; n/n após o término).
- Tela individual com fatura e compras visíveis, mantendo Histórico e Editar.
- Ver compras próprias nas faturas da visão geral e lançamentos, inclusive pendências anteriores. Consulta sem gravação.
- Parcelas antes de Contas por pessoa. Ações existentes e cálculos preservados.

### V1.2.7.5
- Mensagens WhatsApp mensal e extrato completo formatadas com emojis, separadores, valores, parcelas e previsão mensal. Somente apresentação; sem mudanças nos cálculos ou armazenamento.

### V1.2.7.6
- Atalho Novo lançamento em Controle de terceiros, reutilizando os cadastros de cartão e empréstimo. Categoria dispensada para terceiros.
- Faturas sem fundo rosa e menu móvel com destaque único e rótulo Lançamento. Mensagens WhatsApp preservadas.

### V1.2.7.8
- Permite novas compras em faturas com histórico de pagamentos, preservando a alocação anterior entre despesas próprias e de terceiros. Proteções de edição e exclusão mantidas.

### V1.2.7.9
- Visão geral: resultado previsto por referência e projeção de caixa separados; detalhamento da composição; vencimentos ordenados e situações coloridas.
- Central de notificações no cabeçalho: despesas pessoais, faturas e recebimentos de terceiros vencidos ou com vencimento nos próximos três dias. Alertas internos ao aplicativo, não notificações push.
- Cartões: detalhamento do limite utilizado e da fatura mensal por responsável. A divisão de pagamentos bancários entre terceiros é proporcional; diferenças de conciliação, quando existentes, são exibidas separadamente.
- Receitas: referência no próprio mês ou mês seguinte. Receitas antigas mantêm a referência original; alterações de referência de receitas fixas possuem vigência. IDs dos recebimentos permanecem vinculados ao mês previsto original. O fluxo de caixa e a projeção anual permanecem baseados nas datas previstas/reais, enquanto o orçamento utiliza o mês de referência.
- Validação local: sintaxe JavaScript e cenários simulados de recebimento, virada de ano e pagamento de fatura. Integração real Google Sheets e interface em dispositivos ainda requerem homologação.

### V1.2.8.0
- Visão geral: abaixo do saldo acumulado de investimentos, mostra depósitos menos retiradas do mês selecionado. Verde para positivo, vermelho para negativo, cinza para zero. Movimentações excluídas não são consideradas. Sem alteração no saldo acumulado ou nas regras financeiras.

## V1.2.8.1
- Sino após seletor de mês.
- Compra avulsa no Controle de terceiros, sem cartão ou empréstimo; impacto no caixa opcional (padrão não). Recebimentos, alertas, calendário, WhatsApp, exclusão e restauração reutilizam o fluxo existente.


## V1.2.8.2
- Compras avulsas únicas, parceladas e fixas, com valor por parcela, quantidade e encerramento opcional.
- Reajuste de compras fixas pela função existente, preservando recebimentos.
- Impacto opcional no caixa: total na compra única/parcelada; compra fixa com primeira saída na compra e demais saídas nos vencimentos. Reajustes com impacto no caixa somente em meses futuros.

## V1.2.8.3
- Minhas receitas na segunda posição do menu desktop e em Mais no celular, com as funções e o histórico existentes.
- Oito temas salvos por conta na base Google; verde petróleo padrão.
- Ajuda, manual e tour pelas telas reais, sem criar lançamentos. Boas-vindas para contas sem registros financeiros que ainda não concluíram ou dispensaram o tour.
- Botão central móvel abre o formulário e permanece selecionado até outra aba ser escolhida.

## V1.2.8.4
- Controle de terceiros: filtro Origem (Todas, Cartão, Empréstimo, Compra avulsa), combinado com os filtros existentes. Aplica-se aos indicadores, parcelas, contas, previsão e compartilhamento.

## V1.2.8.5
- Visão geral: resultado previsto por referência, descontando os compromissos planejados e somente a parcela das compras à vista não coberta pelo saldo anterior livre.
- Receitas antecipadas reservadas pela referência, líquidas de pagamentos antecipados; movimentações realizadas são ordenadas por data/hora de registro.
- Detalhar valores apresenta a composição do orçamento, uso do saldo anterior e compras à vista individualizadas, além da composição de caixa já existente.
- Sem alterações na fórmula do saldo disponível, saldo previsto final, relatórios ou estrutura de dados. A distribuição é uma convenção de planejamento, não rastreamento bancário.

- Detalhamento de receitas: data prevista, referência financeira, recebido até o mês, saldo a receber, receitas destinadas ao mês seguinte e composição das entradas de caixa (realizadas, previstas e pendentes anteriores). Valores informativos, sem alterar a projeção final.

## V1.2.8.6 — Receita por dia útil e simplificação
- Receitas por dia útil reutilizam a recorrência fixa: diária em centavos × dias da jornada, com reajuste e encerramento existentes. O calendário pode usar o mês previsto de recebimento ou o mês de referência financeira, à escolha do usuário. Ajuste pontual de dias antes de confirmar recebimento.
- Estados e sugestões de municípios pela API pública de localidades do IBGE; digitação manual se indisponível. Feriados nacionais fixos e 9 de julho em SP são automáticos quando habilitados. Outros feriados estaduais, municipais e móveis precisam ser cadastrados em MM-DD ou AAAA-MM-DD; não há cobertura nacional automática de feriados locais nesta versão.
- Destino pessoal padrão ou benefício separado: recebimento confirmado e registro de utilização/estorno, sem somar ao caixa pessoal. Uso registrado no cartão de benefício em Minhas receitas/Visão geral, não no formulário geral de lançamentos.
- Detalhamento com três blocos e seções expansíveis; fórmulas de saldo e projeção preservadas para registros existentes. Lista inicial de cinco lançamentos; resumos por pessoa e seções secundárias recolhíveis.
- Backup JSON integral para guardar os registros originais; restauração automática do JSON não implementada. Atualização manual da planilha. Otimização da identificação de novos registros. O mecanismo de detecção de conflitos pré-existente permanece, sem garantia de transação atômica entre dispositivos.
- Inclui filtro de calendário, detalhes de relatórios recolhidos, saldo de empréstimo ao banco, movimentação mensal por investimento e agrupamento de ações nas compras dos cartões/terceiros. Não foram reformuladas todas as tabelas ou todos os menus de ações. Validar integração com Google e interface em dispositivos reais antes de uso definitivo.

## V1.2.8.7 — Datas brasileiras nos feriados
- Cadastro e edição em DD/MM (anual) ou DD/MM/AAAA (específico), com validação e deduplicação. Formatos anteriores continuam compatíveis. Nenhuma alteração nas fórmulas de saldo.

## V1.2.8.8 — Calendário de trabalho flexível
- Feriados adicionais e feriados trabalhados, em DD/MM ou DD/MM/AAAA, com validação, deduplicação e retirada individual. Exceções trabalhadas prevalecem nos dias da jornada; ajustes manuais mensais continuam prioritários.
- Retirada da opção exclusiva de SP; calendários antigos preservam o 9 de julho quando aplicável, apresentado na lista de adicionais. Novos cadastros não o incluem automaticamente.
- Edições do calendário de receitas existentes têm mês de vigência (mês de recebimento); não alteram meses anteriores e não podem atingir recebimentos confirmados. Feriados nacionais fixos continuam opcionais; móveis e locais permanecem manuais.
- Sem alterações nas fórmulas de saldo ou de projeção.

## V1.2.8.9 — Terceiros a receber na visão geral
- Indicador mensal por vencimento: total, recebido até o mês selecionado, pendente, vencido e parcela pendente com impacto no caixa. Inclui cartões, empréstimos e avulsas.
- Atalho para Controle de terceiros no mês selecionado. Detalhamento recolhível informa devoluções pendentes já consideradas na projeção, incluindo atrasos anteriores no mês atual.
- Nenhuma alteração em cadastro, recebimentos, saldo disponível, resultado previsto ou fórmula de projeção.

## V1.2.9.0 — Visão geral simplificada
- Terceiros a receber no cartão principal: apenas compras avulsas com desconto no saldo, pelo mês de vencimento e saldo pendente após recebimentos confirmados.
- Retirada da caixinha separada de terceiros. Todos os lançamentos do mês são exibidos na mesma tabela, sem limite de cinco.
- Fórmulas financeiras e demais funcionalidades preservadas.

## V1.2.9.1 — Recebimentos de terceiros no caixa pessoal
- Somente devoluções de compras avulsas com cashImpact=true entram no saldo disponível e nas entradas projetadas, inclusive em relatórios e detalhamento. Recebimentos de cartões, empréstimos e avulsas sem desconto permanecem no controle de terceiros.
- Pagamentos reais ao banco e projeções de obrigações bancárias preservados. O recálculo aplica-se também aos registros existentes, sem apagar histórico.
- Ícone PNG recuperado do WebP enviado, para manter o atalho Apple existente.

## V1.2.9.2 — Projeção pessoal
- Projeção pessoal exclui pagamentos realizados e previstos de cartões e empréstimos de terceiros, inclusive na abertura da série. Mantém somente a parte própria da fatura e os fluxos de compras avulsas com impacto no caixa. Detalhamento discrimina saídas e devoluções dessas compras.
- Saldo disponível realizado, orçamento mensal, controle de terceiros e dados existentes mantidos. A projeção pessoal pode divergir do caixa bancário real quando há pagamentos de terceiros. Relatórios projetados acompanham a mesma regra; realizados permanecem intactos.

## V1.2.9.3 — Resultado mensal simplificado
- Resultado previsto = receitas pessoais do mês de referência menos despesas pessoais totais do mês, pagas ou pendentes. Remove a prioridade de consumo do saldo anterior.
- Detalhamento do orçamento simplificado. Saldo disponível, terceiros a receber, projeção de caixa e referência das receitas preservados.
- Sem alteração de estrutura ou migração de dados.

## V1.2.9.4 — Resultado mensal e saldo livre previsto
- Resultado mensal por referência: exclui compras únicas diretas integralmente pagas via Pix, débito ou dinheiro; mantém compromissos planejados mesmo pagos, receitas pessoais e exclusão de terceiros/investimentos.
- Saldo livre previsto abaixo dos três indicadores, somente quando há receita do mês seguinte incluída no caixa projetado até o mês escolhido. Considera recebimentos efetivos e parcelas ainda previstas no próprio mês, sem duplicação. Nome do mês automático e virada de ano.
- Três indicadores lado a lado também em telas estreitas. Detalhamento mostra a reserva e o saldo livre. Saldo disponível e projeção total mantidos; nenhuma migração.
- Validação de sintaxe e cenários locais; integração Google e apresentação em dispositivos reais requerem teste.

## V1.2.9.5 — Identificação e verificação automática de versão
- Versão em Configurações e na tela de login. Verifica version.json na abertura, ao retornar ao aplicativo e a cada cinco minutos com a tela ativa. Consulta sem cache e sem credenciais.
- Aviso de nova versão com botão Atualizar agora; não recarrega sozinho nem interrompe salvamentos ou formulários abertos. Reabre com URL única e arquivos JS/CSS versionados.
- Publicar os oito arquivos juntos na raiz do GitHub Pages. Em cada atualização futura, alterar APP_VERSION, version.json, versão do login e parâmetros JS/CSS de index.html. O aviso só funciona após instalar esta versão pela primeira vez; celulares com versões anteriores precisam abrir o endereço atualizado manualmente.
- Nenhum cálculo ou esquema de dados alterado. A disponibilidade depende da publicação do GitHub Pages; não é possível forçar a atualização de um aparelho offline ou de uma versão que ainda não possua o verificador.

## V1.2.9.6 — Receitas por competência nos relatórios
- Receita, receita acumulada e sobra do mês dos relatórios respeitam a referência financeira, inclusive virada do ano, antecipações e recebimentos parciais. Dashboard e exportação anual Excel seguem a mesma regra.
- Projetado mostra as receitas previstas por referência; realizado agrupa apenas recebimentos efetivos por referência do registro. Se o cadastro original não existir, usa a data real de recebimento como fallback.
- A sobra do mês é a receita menos a despesa apresentada. Investimentos e terceiros permanecem informativos. Despesas e saldos acumulados mantêm a lógica de caixa original; saldo de abertura usa os fluxos de caixa.
- Visão geral, detalhamento de caixa, reserva do mês seguinte, Google Sheets e estrutura de dados permanecem inalterados.

## V1.2.9.7 — Despesas por competência nos relatórios
- Despesas, despesas acumuladas, sobra, categorias, cartões e comprometimento das visões mensal/anual e do Excel seguem o vencimento da parcela ou a competência da fatura.
- Projetado considera os compromissos integrais, inclusive quando pagos antecipadamente, sem repetir pagamentos; realizado considera os pagamentos efetivos, inclusive parciais, atribuídos ao vencimento. Pagamentos órfãos sem referência de vencimento utilizam a data real.
- Compras próprias e de terceiros em uma mesma fatura são separadas pela lógica existente de alocação. O detalhamento por categoria distribui a parte pessoal proporcionalmente, com arredondamento em centavos.
- Saldo acumulado, gráfico de caixa, tela principal e detalhamento financeiro permanecem inalterados. Não há migração de dados.

## V1.2.9.8 — Saldo acumulado por competência nos relatórios
- Saldo acumulado = saldo inicial configurado + sobras por competência de todos os meses até o selecionado. A abertura do ano também segue competência, sem contar novamente receitas ou despesas antecipadas de dezembro para janeiro.
- Cabeçalho sem “(caixa)”; gráfico, saldo anterior, saldo final e exportação Excel seguem a mesma regra. Reservas e terceiros permanecem informativos, sem integrar a soma das sobras pessoais.
- Saldo disponível, saldo previsto final e detalhamento de caixa da visão geral não foram alterados. Sem migração de dados.

## V1.2.9.9 — Recebimentos, adiantamentos e quitação com desconto

- Receitas aparecem nos lançamentos e recebimentos do mês de sua data prevista, com indicação da referência financeira quando for o mês seguinte.
- Recebimento definitivo atualiza somente a ocorrência confirmada; parcial mantém a diferença pendente. O estorno recalcula a previsão e preserva o cadastro recorrente.
- Controle de terceiros: "Adiantar pagamento" registra o valor realmente pago, a data e a previsão de devolução. O reembolso vinculado recompõe o saldo disponível até o valor adiantado, sem entrar na receita pessoal. Em faturas, o pagamento é lançado na própria fatura, sem duplicação. Uma antecipação por parcela; valores já pagos sem vínculo individual limitam a antecipação para evitar duplicidade.
- Pagamentos pessoais diretos, inclusive empréstimos e financiamentos: "Quitar com desconto" registra a economia, reduz a despesa efetiva e encerra o saldo da parcela; não altera parcelas futuras. Para faturas de cartão e terceiros, a quitação mantém as regras anteriores.
- A planilha existente permanece compatível; novos campos são adicionados apenas aos registros criados pelas novas operações. Faça backup antes de publicar.
