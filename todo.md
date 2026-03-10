# Sistema de Gestão de Estoque Inteligente para Open Bar - TODO

## Fase 1: Estrutura de Banco de Dados e API Backend

### Modelos de Dados
- [ ] Tabela de eventos (id, nome, data, hora_inicio, hora_fim, status)
- [ ] Tabela de bares (id, evento_id, nome, localizacao, capacidade_armazenamento)
- [ ] Tabela de produtos (id, nome, categoria, unidade_medida, alcoolico)
- [ ] Tabela de estoque_inicial (id, evento_id, bar_id, produto_id, quantidade)
- [ ] Tabela de estoque_central (id, evento_id, produto_id, quantidade)
- [ ] Tabela de movimentacoes (id, tipo, origem_id, destino_id, produto_id, quantidade, timestamp)
- [ ] Tabela de relatorios_estoque (id, evento_id, bar_id, timestamp, dados_json)
- [ ] Tabela de chat_mensagens (id, evento_id, usuario_id, bar_id, conteudo, timestamp)
- [ ] Tabela de recomendacoes_sistema (id, evento_id, timestamp, tipo, dados_json, aceita)

### APIs Backend
- [ ] CRUD de eventos (criar, listar, atualizar, encerrar)
- [ ] CRUD de bares por evento
- [ ] CRUD de produtos
- [ ] API de registro de estoque inicial
- [ ] API de envio de relatório de estoque (chat/formulário)
- [ ] API de chat interno (enviar/receber mensagens)
- [ ] API de listagem de movimentações por evento
- [ ] API de geração de relatório final consolidado

## Fase 2: Motor de Inteligência Estatística

### Cálculos e Análises
- [ ] Calcular velocidade de consumo por produto/bar (unidades/hora)
- [ ] Prever consumo total até fechamento do evento
- [ ] Identificar produtos com maior saída por bar
- [ ] Detectar padrões de consumo e correlações entre produtos
- [ ] Calcular coeficientes de distribuição ótima
- [ ] Implementar alertas de esgotamento iminente
- [ ] Gerar recomendações de transferência automática entre bares
- [ ] Calcular índices de eficiência operacional

### Processamento de Relatórios
- [ ] Parser de mensagens de chat para extrair dados de estoque
- [ ] Validação de dados de entrada
- [ ] Armazenamento de histórico de relatórios
- [ ] Trigger automático de análise após cada relatório

## Fase 3: Interface Frontend - Dashboard e Controle

### Páginas Principais
- [ ] Página de login/autenticação
- [ ] Dashboard principal (visão geral de todos os eventos ativos)
- [ ] Página de criação/configuração de evento
- [ ] Painel de controle do evento (tempo real)
- [ ] Chat interno integrado
- [ ] Painel de recomendações e alertas
- [ ] Página de histórico de movimentações
- [ ] Página de relatório final

### Componentes de UI
- [ ] Card de status de bar (estoque atual, velocidade consumo, alertas)
- [ ] Gráfico de consumo em tempo real
- [ ] Lista de recomendações com ações rápidas
- [ ] Chat box com histórico
- [ ] Tabela de movimentações
- [ ] Modal de entrada de dados de estoque
- [ ] Indicadores visuais de saúde de estoque

## Fase 4: Relatório Final e Análises

### Relatório Consolidado
- [ ] Consumo total por produto
- [ ] Saída detalhada de cada bar
- [ ] Retiradas da central de distribuição
- [ ] Cálculo de eficiência (% atendido sem central)
- [ ] Timeline completa de movimentações
- [ ] Recomendações para próximos eventos

### Dashboard Analítico
- [ ] Estatísticas históricas de eventos
- [ ] Produtos mais consumidos
- [ ] Performance de bares
- [ ] Tendências de consumo
- [ ] Sugestões de otimização

## Fase 5: Testes e Ajustes Finais

### Testes
- [ ] Testes unitários do motor de IA
- [ ] Testes de API
- [ ] Testes de interface
- [ ] Teste de carga com múltiplos bares
- [ ] Validação de fluxo completo de evento

### Ajustes
- [ ] Otimizações de performance
- [ ] Melhorias de UX baseado em testes
- [ ] Documentação de uso
- [ ] Guia de administrador

## Status Geral
- [x] Projeto inicializado com scaffold web-db-user
- [x] Banco de dados estruturado (10 tabelas)
- [x] APIs backend implementadas com tRPC
- [x] Motor de IA desenvolvido (intelligence.ts)
- [x] Serviço de análise de estoque (stockAnalysis.ts)
- [x] Frontend: Home, EventDashboard, ChatBox, BarStockPanel, RecommendationsPanel
- [x] Relatório final consolidado (EventReport.tsx)
- [x] Testes e ajustes finais
