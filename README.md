# Controle Financeiro — versão inicial de teste

Envie index.html, style.css, app.js e privacidade.html à raiz do repositório controle-financeiro. Acesse https://sunshineacaiteria.github.io/controle-financeiro/ e entre com um usuário de teste autorizado. Não envie credenciais secretas.

A base é criada no Drive do usuário com uma propriedade de identificação. As 12 abas armazenam ID e registro JSON; parcelas e faturas são calculadas pelo site, não materializadas nas abas nesta versão. Não edite o JSON manualmente. Os valores são armazenados em centavos. O aplicativo não usa Firebase nem armazenamento local de tokens.

Teste primeiro com dados fictícios: criar compra, pagar parcialmente, sair e entrar, verificar persistência, abrir outra conta autorizada, criar sonho, depositar e retirar. OAuth em teste pode exigir nova autorização. O site não foi testado com credenciais reais. Não utilize simultaneamente em duas abas: a verificação de mudanças não é uma trava transacional entre dispositivos. Em caso de falha na criação inicial, confira a planilha no Drive antes de tentar novamente.

Limitações: primeiro vencimento do cartão é manual; não há cálculo automático por fechamento, limite disponível, exportação, importação, instalação PWA, filtros avançados ou edição individual de parcelas. A aba de histórico registra operações básicas; restauração e exclusões exigem revisão antes de uso real. Não há suporte offline. Esta é uma versão inicial, não uma versão definitiva validada.
