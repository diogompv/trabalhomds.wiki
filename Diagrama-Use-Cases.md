

![Alt text](https://github.com/user-attachments/assets/46c90c20-cfca-4d84-b324-8060c756ab3a)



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
  2. Sistema exibe uma lista de reservas existentes (se aplicável).  
  3. Usuário opta por criar, consultar, editar ou cancelar uma reserva.  
  4. Sistema apresenta opções de busca e filtros para encontrar reservas (datas, quartos, etc.).  
  5. Usuário seleciona os critérios de busca e realiza a busca.  
  6. Sistema apresenta resultados da busca.  
  7. Usuário realiza a ação desejada (criação, consulta, edição, cancelamento).  
  8. Sistema atualiza a lista de reservas e exibe mensagem de sucesso.  

## 3. Consultar Manutenção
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

## 5. Confirmar Reserva
- **Ator Principal:** Gestor, Funcionário  
- **Cenário de Sucesso Principal:**  
  1. Usuário seleciona a opção "Confirmar Reserva".  
  2. Sistema apresenta uma lista de reservas pendentes de confirmação.  
  3. Usuário seleciona a reserva para confirmação.  
  4. Sistema confirma a reserva e envia notificação ao hóspede (se aplicável).  
  5. Sistema atualiza o status da reserva e exibe mensagem de sucesso.  

## 6. Cancelar Reserva
- **Ator Principal:** Hóspede  
- **Cenário de Sucesso Principal:**  
  1. Hóspede seleciona a opção "Cancelar Reserva".  
  2. Sistema apresenta a lista de reservas do hóspede.  
  3. Hóspede seleciona a reserva que deseja cancelar.  
  4. Sistema solicita confirmação do cancelamento.  
  5. Hóspede confirma o cancelamento.  
  6. Sistema cancela a reserva e notifica o gestor/funcionário (se aplicável).  
  7. Sistema exibe mensagem de sucesso.  

## 7. Pedido de Reserva
- **Ator Principal:** Hóspede  
- **Cenário de Sucesso Principal:**  
  1. Hóspede seleciona a opção "Pedido de Reserva".  
  2. Sistema apresenta opções de busca e filtros para encontrar quartos disponíveis.  
  3. Hóspede seleciona os critérios de busca e realiza a busca.  
  4. Sistema apresenta resultados da busca.  
  5. Hóspede seleciona o quarto desejado e preenche os dados da reserva (datas, número de hóspedes, etc.).  
  6. Sistema registra o pedido de reserva e envia notificação ao gestor/funcionário.  
  7. Sistema exibe mensagem de sucesso.  

## 8. Avaliações Hóspedes
- **Ator Principal:** Hóspede  
- **Cenário de Sucesso Principal:**  
  1. Hóspede seleciona a opção "Avaliações Hóspedes".  
  2. Sistema apresenta a lista de estadias do hóspede.  
  3. Hóspede seleciona a estadia que deseja avaliar.  
  4. Sistema apresenta formulário de avaliação (pontuação, comentários).  
  5. Hóspede preenche o formulário e envia a avaliação.  
  6. Sistema registra a avaliação e exibe mensagem de sucesso.  

## 9. Histórico Hóspede
- **Ator Principal:** Gestor, Funcionário, Hóspede  
- **Cenário de Sucesso Principal:**  
  1. Usuário seleciona a opção "Histórico Hóspede".  
  2. Sistema solicita o identificador do hóspede.  
  3. Usuário informa o identificador.  
  4. Sistema exibe o histórico de reservas, ocorrências e avaliações do hóspede.  
