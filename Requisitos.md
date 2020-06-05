** ** 
Requisitos funcionais:
** **
RF1 -Lista Colaboradores - Sistema deve exibir para o usuário os colaboradores que estiverem cadastrados demonstrando seu **nome completo, matrícula e e-mail**

| Comando | Descrição |
| --- | --- |
| git status | Lista de todos os arquivos modificados ou novos |
| git diff | Mostra as diferenças do arquivo que não foram preparadas |

RF2 - Lista Recursos - Sistema deve exibir para o usuário os recursos cadastrados, dada ao opção de aplicar filtros de três tipos de exibição: **equipamentos móveis, espaços físicos e itens de mobília**. Essa mesma lista deve demonstrar o **nome, quantidade, código numérico, preço e tipo** do recurso.

RF3 - Lista Reservas - Sistema deve exibir para o usuário as reservas feitas por colaboradores com os resultados com filtro por **período de tempo**. **Reservas antigas** devem ter **seus respectivos custos** e **futuras reservas** precisam ter uma **simulação de quanto custaria** para ser feita a reserva. Dentro da lista de reservas, juntamente com a reserva individual, deve ser apresentado o **custo total** das reservas feitas no período selecionado. Em Exibição, deve ser demonstrado pelo sistema o **código numérico** da reserva, **o colaborador**, **recursos reservados** e, por fim, **o período de reserva**.

RF4 - Lista do custo total por colaborador - Sistema deve exibir para o usuário o **custo total** para **cada colaborador** em **determinada fatia de tempo**

RF5 - Lista de custo total por recurso - Sistema deve exibir para o usuário o **custo total** para **cada recurso** para reserva em **determinada fatia de tempo**. Utilizar calendário (Dia X/Mes X/ Ano Y) -> (Dia Y/Mes Y/Ano Y).

RF6 - Criação Reserva - Sistema deve permitir que o usuário **crie reserva de recursos** em que haja um **colaborador**, **recursos**, **quantidades** e **periódo** de reserva para **cada** recurso. Sistema **obrigatoriamente** deve garantir que a **reserva** não contenha quantidades indisponíveis de recurso.

RF7 - Exclusão Reserva - Sistema deve permitir que o usuário faça a *exclusão de reserva* que não esteja no presente, nas no **prazo futuro**. Reservas **já concluídas** não devem ter opção ou serem optáveis para exclusão.  
** **
Requisitos não funcionais:
** ** 
RNF1 - Tempo Mínimo de Reserva - Tempo mínimo de reserva para **espaços físicos e equipamentos móveis** é de **1 dia**. Para **Mobília**, o mínimo é 4. 

RNF2 - Classificar Recursos - Os recursos **devem** ser classificados como **espaços físicos, itens de mobília** ou **equipamentos móveis**.

RNF3 - Cálculo de custos - Quando calcular o custo de reserva de espaços físicos, deve ser verificado: Custo padrão do metro quadrado e adicional por assento. (Ambos são globais e podem sofrer mudanças pelo usuário). Para **Mobília e móveis**  utilizar o custo unitário diário.