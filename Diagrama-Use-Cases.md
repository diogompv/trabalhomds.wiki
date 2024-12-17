
![Alt text](https://github.com/user-attachments/assets/68892ce4-3fab-4606-9914-c19b59f574d5)


# Casos de Uso

## 1. Gerenciar Quartos
- **Ator Principal:** Gestor  
- **Cenário de Sucesso Principal:**  
  1. Gestor seleciona a opção "Gerenciar Quartos".  
  2. Sistema exibe uma lista de quartos disponíveis.  
  3. Gestor opta por criar, editar ou remover um quarto.  
  4. Sistema apresenta formulário para cadastro/edição de quarto (capacidade, tipo de vista, etc.).  
  5. Gestor preenche o formulário e confirma a ação.  
  6. Sistema atualiza a lista de quartos. 

- **3a: Remoção do Quarto**  
    1. O gestor seleciona um quarto existente.  
    2. O gestor confirma a remoção do quarto.  
    3. O sistema remove o quarto da base de dados.  
    4. O sistema confirma a remoção do quarto.  
 

## 2. Gerenciar Reservas
- **Ator Principal:** Gestor, Funcionário.
- **Cenário de Sucesso Principal:**
  1. Usuário seleciona a opção "Gerenciar Reservas".  
  2. Sistema exibe uma lista de reservas existentes.  
  3. Usuário opta por criar, editar ou cancelar uma reserva.  
  4. Sistema apresenta opções de busca e filtros para encontrar reservas (datas, quartos, etc.).  
  5. Usuário seleciona os critérios de busca e realiza a busca.  
  6. Sistema apresenta resultados da busca.  
  7. Usuário realiza a ação desejada (criação, consulta, edição, cancelamento).  
  8. Sistema atualiza a lista de reservas e exibe mensagem de sucesso.

- **3a:Confirmar Pedido de Reserva**  
    1. Usuário opta por Consultar Pedidos de Reserva.
    2. Usuário confirma pedido.
    3. Sistema atualiza a lista de reservas e lista de pedidos e exibe mensagem de sucesso.

- **3b:Negar Pedido de Reserva** 
    1. Usuário opta por Consultar Pedidos de Reserva.
    2. Usuário recusa pedido.
    3. Sistema atualiza a lista de pedidos e exibe mensagem de sucesso;



    

## 3. Consultar/Registar Manutenção
- **Ator Principal:** Funcionário, Gestor  
- **Cenário de Sucesso Principal:**  
  1. Usuário seleciona a opção "Consultar Manutenção".  
  2. Sistema exibe uma lista de quartos com problemas de manutenção.  
  3. Usuário seleciona um quarto para visualizar detalhes da manutenção.  
  4. Sistema apresenta informações sobre o tipo de manutenção necessária.  
  5. Usuário registra a manutenção realizada.  
  6. Sistema atualiza o status do quarto e exibe mensagem de sucesso.  

## 4. Registrar Ocorrências
- **Ator Principal:** Gestor, Funcionário, Hóspede  
- **Cenário de Sucesso Principal:**  
  1. Usuário seleciona a opção "Registrar Ocorrências".  
  2. Sistema solicita informações sobre a ocorrência (data, hora, descrição).  
  3. Usuário preenche o formulário e confirma o registro.  
  4. Sistema registra a ocorrência no histórico do hóspede e exibe mensagem de sucesso.  


## 5. Cancelar Reserva
- **Ator Principal:** Hóspede  
- **Cenário de Sucesso Principal:**  
  1. Hóspede seleciona a opção "Cancelar Reserva".  
  2. Sistema apresenta a lista de reservas do hóspede.  
  3. Hóspede seleciona a reserva que deseja cancelar.  
  4. Sistema solicita confirmação do cancelamento.  
  5. Hóspede confirma o cancelamento.  
  6. Sistema exibe mensagem de sucesso.  

## 6. Pedido de Reserva
- **Ator Principal:** Hóspede  
- **Cenário de Sucesso Principal:**  
  1. Hóspede seleciona a opção "Pedido de Reserva".  
  2. Sistema apresenta opções de busca e filtros para encontrar quartos disponíveis.  
  3. Hóspede seleciona os critérios de busca e realiza a busca.  
  4. Sistema apresenta resultados da busca.  
  5. Hóspede seleciona o quarto desejado e preenche os dados da reserva (datas, número de hóspedes, etc.).  
  6. Sistema registra o pedido de reserva e envia notificação para o sistema.  
  7. Sistema exibe mensagem de sucesso.  

## 7. Avaliações Hóspedes
- **Ator Principal:** Hóspede  
- **Cenário de Sucesso Principal:**  
  1. Hóspede seleciona a opção "Avaliações Hóspedes" apos ate um mês de fim da sua estadia.  
  2. Sistema apresenta a lista de estadias do hóspede.  
  3. Hóspede seleciona a estadia que deseja avaliar.  
  4. Sistema apresenta formulário de avaliação (pontuação, comentários).  
  5. Hóspede preenche o formulário e envia a avaliação.  
  6. Sistema registra a avaliação e exibe mensagem de sucesso.  

- **1a:Nao há avaliação**  
    1. Hospede não seleciona a opção ou não procede a avaliação dentro do tempo permitido.
    2. Sistema registra que não houve avaliação.
    3. Sistema remove opção de avaliação.

## 9. Histórico Hóspede
- **Ator Principal:** Gestor, Funcionário, Hóspede  
- **Cenário de Sucesso Principal:**  
  1. Usuário seleciona a opção "Histórico Hóspede".  
  2. Sistema solicita o identificador do hóspede.  
  3. Usuário informa o identificador.  
  4. Sistema exibe o histórico de reservas, ocorrências e avaliações do hóspede.  
