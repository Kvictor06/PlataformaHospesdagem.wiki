# Casos de Uso para a Aplicação de Automação de Reservas de Quartos de Hotel

## Casos de Uso Resumidos

### Caso de Uso 1: Realizar Reserva
- **Ator Principal:** Hóspede
- **Descrição:** O hóspede reserva um quarto de hotel com base em datas e preferências pessoais.

### Caso de Uso 2: Gerenciar Reservas
- **Ator Principal:** Hóspede
- **Descrição:** O hóspede pode visualizar, modificar ou cancelar reservas existentes.

### Caso de Uso 3: Gerenciar Disponibilidade
- **Ator Principal:** Funcionário do Hotel
- **Descrição:** O funcionário do hotel atualiza a disponibilidade de quartos e bloqueia quartos para manutenção.

### Caso de Uso 4: Relatórios de Ocupação
- **Ator Principal:** Gerente do Hotel
- **Descrição:** O gerente do hotel gera relatórios de ocupação para análise e planejamento.

## Casos de Uso Informais

### Caso de Uso 5: Configurar Notificações
- **Ator Principal:** Hóspede
- **Descrição:** O hóspede configura notificações por e-mail para receber informações sobre a reserva.

### Caso de Uso 6: Verificar Disponibilidade de Quartos Vagos
- **Ator Principal:** Hóspede
- **Descrição:** O hóspede verifica a disponibilidade de quartos vagos sem fazer uma reserva.

### Caso de Uso 7: Aprovar Reservas Pendentes
- **Ator Principal:** Gerente do Hotel
- **Descrição:** O gerente do hotel revisa e aprova reservas pendentes feitas por hóspedes.

### Caso de Uso 8: Verificar Estatísticas de Reservas
- **Ator Principal:** Analista de Dados
- **Descrição:** O analista de dados verifica as estatísticas de reservas para identificar tendências de demanda.

## Casos de Uso Completos

### Caso de Uso 9: Selecionar Quartos Específicos
- **Ator Principal:** Hóspede
- **Pré-condições:** Hóspede autenticado.
- **Fluxo Principal:**
    1. O hóspede pesquisa quartos disponíveis.
    2. O hóspede seleciona quartos específicos com base em preferências.
    3. O sistema verifica a disponibilidade dos quartos selecionados.
- **Pós-condições:** Reservas criadas para os quartos selecionados.

### Caso de Uso 10: Gerar Relatório de Receita
- **Ator Principal:** Gerente do Hotel
- **Pré-condições:** Gerente autenticado.
- **Fluxo Principal:**
    1. O gerente seleciona o período de tempo para o relatório.
    2. O sistema gera um relatório de receita que inclui detalhes das reservas e receita total.
- **Pós-condições:** Relatório de receita gerado e disponível para download.

### Caso de Uso 11: Cancelar Reservas em Grupo
- **Ator Principal:** Gerente do Hotel
- **Pré-condições:** Gerente autenticado.
- **Fluxo Principal:**
    1. O gerente seleciona um grupo de reservas relacionadas a um evento.
    2. O sistema exibe todas as reservas do grupo.
    3. O gerente cancela todas as reservas do grupo.
- **Pós-condições:** Reservas do grupo canceladas e hóspedes notificados.

### Caso de Uso 12: Avaliar Experiência do Hóspede
- **Ator Principal:** Hóspede
- **Pré-condições:** Hóspede autenticado.
- **Fluxo Principal:**
    1. O hóspede fornece feedback sobre a experiência de reserva e estadia.
    2. O sistema registra o feedback.
- **Pós-condições:** Feedback registrado para análise e melhoria contínua.
