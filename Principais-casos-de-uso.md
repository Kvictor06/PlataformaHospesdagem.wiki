# Casos de Uso Principais - Sistema de Automação de Reservas de Quartos de Hotel

## Caso de Uso 1: Realizar Reserva

**Descrição:** Este caso de uso permite que os hóspedes realizem uma reserva de quarto de hotel.

**Ator Principal:** Hóspede

**Fluxo Principal:**
1. O hóspede acessa a plataforma de reserva de quartos de hotel.
2. O hóspede pesquisa disponibilidade de quartos, inserindo datas de check-in e check-out, número de hóspedes e outros critérios.
3. O sistema exibe uma lista de quartos disponíveis com detalhes, incluindo preço e comodidades.
4. O hóspede seleciona um quarto e fornece informações pessoais, como nome, informações de contato e dados de pagamento.
5. O sistema verifica a disponibilidade do quarto e a validade das informações fornecidas pelo hóspede.
6. Se a reserva for bem-sucedida, o sistema confirma a reserva e gera um número de confirmação, que é enviado por e-mail ao hóspede.
7. O hóspede recebe um comprovante de reserva.

**Fluxos Alternativos:**
- Se o quarto selecionado não estiver disponível no momento da reserva, o sistema notificará o hóspede e oferecerá opções alternativas.
- Se as informações fornecidas pelo hóspede forem inválidas ou incompletas, o sistema solicitará correções.

## Caso de Uso 2: Gerenciar Reservas

**Descrição:** Este caso de uso permite que os hóspedes e os funcionários do hotel gerenciem as reservas existentes.

**Ator Principal:** Hóspede, Funcionário do Hotel

**Fluxo Principal:**
1. O ator acessa a plataforma de gerenciamento de reservas.
2. O sistema exibe uma lista de todas as reservas atuais e futuras relacionadas ao ator.
3. O ator pode visualizar detalhes de uma reserva específica, incluindo datas, preço, status e informações do hóspede.
4. O ator pode modificar uma reserva (por exemplo, alterar datas, adicionar/remover hóspedes) ou cancelá-la, desde que esteja dentro dos prazos permitidos.

**Fluxos Alternativos:**
- Se o ator tentar modificar ou cancelar uma reserva fora dos prazos permitidos, o sistema notificará sobre qualquer penalidade ou restrição.
- Se houver alterações na reserva, o sistema atualizará automaticamente os detalhes da reserva.

## Caso de Uso 3: Gerenciar Disponibilidade de Quartos

**Descrição:** Este caso de uso permite que os funcionários do hotel gerenciem a disponibilidade de quartos.

**Ator Principal:** Funcionário do Hotel

**Fluxo Principal:**
1. O funcionário do hotel acessa o sistema de gerenciamento de disponibilidade de quartos.
2. O sistema exibe um calendário com informações sobre a ocupação atual dos quartos.
3. O funcionário pode bloquear quartos para manutenção, liberar quartos para reserva ou alterar a disponibilidade com base em demanda futura.
4. O sistema atualiza automaticamente a disponibilidade nos canais de reserva online.

**Fluxos Alternativos:**
- Se um quarto estiver bloqueado para manutenção, o sistema notificará sobre a data prevista de disponibilidade.
- Se um quarto estiver em manutenção, o sistema não permitirá reservas para esse quarto.
