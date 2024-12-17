# Requisitos de Sistema

## Funcionais

### Gestão de Quartos
- Gerenciar quartos:
  - Criar 
  - Ver 
  - Editar 
  - Eliminar
- Armazenar informações detalhadas dos quartos:
  - Capacidade
  - Camas
  - Vista
  - Cozinha
  - Banheiros
  - Varanda

### Gestão de Manutenção
- Listar quartos que precisam de manutenção.
- Registrar manutenções realizadas, incluindo detalhes como tipo de manutenção e data.

### Gestão de Reservas
- Registrar reservas, associando hóspedes e quartos.
- Sugerir quartos para reservas com base em critérios (datas, tipologia, capacidade).
- Confirmar reservas feitas por hóspedes.
- Cancelar reservas.

### Gestão de Ocorrências
- Registrar ocorrências durante as estadias (ex.: queixas, comportamentos inadequados).
- Associar ocorrências ao histórico de hóspedes.

### Gestão de Avaliações
- Permitir que os hóspedes registrem avaliações da estadia até 1 mês após o final.
- Associar as avaliações ao histórico de reservas.

### Gestão de Hóspedes
- Registrar hóspedes com seus dados pessoais.
- Manter histórico de reservas, ocorrências e avaliações.

### Autenticação e Controle de Acesso
- Implementar autenticação para diferenciar gestores, funcionários e hóspedes.
- Garantir acesso controlado às operações com base no tipo de utilizador.

## Não Funcionais

### Performance
- Capacidade de lidar com até 1.000 operações simultâneas.
- Garantir tempos de resposta inferiores a 2 segundos.

### Segurança
- Utilizar protocolos seguros para transmissão de dados (HTTPS).
- Proteger dados sensíveis dos hóspedes (ex.: encriptação de informações pessoais).

### Escalabilidade
- Projetar o sistema para suportar o aumento do número de quartos, reservas e hóspedes.

### Confiabilidade
- Garantir a integridade das reservas mesmo em situações de falha do sistema.

### Usabilidade
- Interface simples e intuitiva para cada tipo de utilizador.
- Documentação clara sobre o uso do sistema.
