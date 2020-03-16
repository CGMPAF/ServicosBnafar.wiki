A transmissão dos arquivos XML por meio do web service poderá ser realizada em tempo real (métodos síncronos) ou em pacotes de dados (métodos assíncronos), da seguinte forma:

**I – Método Informar:**

Para o envio em lotes de registros, os pacotes poderão ser transmitidos a cada 30 dias ou em intervalos menores (ex: diário, semanal), até o dia 15 do mês subsequente à competência de referência. Já para os síncronos, preferencialmente, a transmissão deverá ocorrer assim que o registro for gerado no sistema local.

Ex: Dispensação ocorrida em 07/03 pode ser transmitida até 15/04.

Os dados de posição de estoque deverão ser transmitidos minimamente uma vez ao mês, com a data do último dia do mês, para os métodos síncronos e assíncronos. Mas caso queira, o ente pode transmitir a posição de estoque de vários dias do mês.

**II – Métodos Retificar e Excluir:**

A retificação ou exclusão dos dados enviados deverá ocorrer até o fim do mês subsequente ao de referência do pacote que contém o erro. Esse prazo é aplicado para o envio de dados assíncronos e síncronos.

Ex: Um registro de dispensação que ocorreu em 07/03 pode ser excluído até o dia 30/04.