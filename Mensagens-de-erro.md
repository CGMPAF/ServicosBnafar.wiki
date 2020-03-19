Segue especificado abaixo as mensagens de erro que o serviço pode retornar aos usuários.

Código Erro | Descrição Mensagem | Motivo
----------- | ------------------ | ------
**MSG01** | Código IBGE inválido. | O código IBGE informado não corresponde a nenhum código de município ou UF. Verifique se foi informado um código com 6 (município ) ou 2 (UF) dígitos. Consulte os códigos IBGE nesse [link](https://www.ibge.gov.br/explica/codigos-dos-municipios.php), lembrando que o município deve ser informado sem o dígito verificador.
**MSG02**| O usuário autenticado não pode executar requisições para o código IBGE {código IBGE}. | Foi informado o código IBGE de um ente federado distinto do perfil que o usuário possui autorizado no SCPA (Sistema de Cadastro e Permissão de Acesso do Ministério da Saúde).
**MSG03**| O código IBGE do Município é inválido. | O código IBGE enviado não corresponde a nenhum código de município. Consulte os códigos IBGE nesse [link](https://www.ibge.gov.br/explica/codigos-dos-municipios.php), lembrando que o município deve ser informado sem o dígito verificador.
**MSG04** | O código IBGE da UF é inválido. | O código IBGE enviado não corresponde a nenhum código de UF. Consulte os códigos IBGE nesse [link](https://www.ibge.gov.br/explica/codigos-dos-municipios.php).
**MSG06** | O estabelecimento informado não consta no CNES. | O código CNES (Cadastro Nacional de Estabelecimentos de Saúde) enviado foi consultado na base de dados do CNES no Datasus e o mesmo não foi localizado. Consulte o CNES correto nesse [link](http://cnes.datasus.gov.br/).
**MSG07** | O CNES não está cadastrado no Código IBGE informado. | Foi informado um código CNES (Cadastro Nacional de Estabelecimentos de Saúde) de um estabelecimento de saúde situado em outro município/estado distinto do qual o usuário possui perfil autorizado no SCPA. Essa verificação é realizada após a consulta do município de endereço do estabelecimento no CNES. A consulta pode ser realizada nesse [link](http://cnes.datasus.gov.br/).
**MSG08** | Informação inválida conforme domínios do campo. | 
**MSG09** | Para o item {item} o Número do produto é inválido. | 
**MSG10** | Para o item {item} o Programa de Saúde é inválido. | 
**MSG11** | A data informada não pode ser superior à data atual. | Para determinados campos, o web service critica o recebimento de datas futuras, como por exemplo a data de recebimento de uma entrada de produto.
**MSG12** | O CNPJ não consta no cadastro da Receita Federal. | O CNPJ (Cadastro Nacional de Pessoa Jurídica) enviado para o web service foi consultado na base de dados da Receita Federal no Datasus e o mesmo não foi localizado.
**MSG13** | Os campos CNPJ do Fabricante e Fabricante Internacional não podem ser preenchidos simultaneamente e/ou não foram informados. | 
**MSG14** | O tipo de entrada é inválido. | 
**MSG15** | O registro já consta na base de dados com o código de registro {código de registro}. | O serviço verificou que o registro enviado já foi encaminhado anteriormente pelo usuário. Nesse caso, trata-se de um registro duplicado que o usuário enviou para o web service. Isso ocorre quando todos os campos de um registro são iguais aos outros de um registro anterior. 
**MSG16** | O prazo para inclusão desse registro foi expirado em {dd/mm/aaaa}. | O serviço verificou que o usuário enviou uma requisição fora do prazo permitido. Consulte [aqui](https://github.com/CGMPAF/ServicosBnafar/wiki/Prazos-para-envios,-consultas,-retifica%C3%A7%C3%B5es-e-exclus%C3%B5es) os prazos para enviar os dados.
**MSG17** | O prazo para retificação desse registro foi expirado em {dd/mm/aaaa}. | O serviço verificou que o usuário enviou uma requisição fora do prazo permitido. Consulte [aqui](https://github.com/CGMPAF/ServicosBnafar/wiki/Prazos-para-envios,-consultas,-retifica%C3%A7%C3%B5es-e-exclus%C3%B5es) os prazos para retificar os dados.
**MSG18** | O prazo para exclusão desse registro foi expirado em {aa/mm/aaaa}. | O serviço verificou que o usuário enviou uma requisição fora do prazo permitido. Consulte [aqui](https://github.com/CGMPAF/ServicosBnafar/wiki/Prazos-para-envios,-consultas,-retifica%C3%A7%C3%B5es-e-exclus%C3%B5es) os prazos para excluir os dados.
**MSG19** | Protocolo não encontrado. | O serviço verificou que o número de protocolo consultado não existe na base de dados. Verifique se o protocolo já foi excluído ou retificado. 
**MSG20** | Registro não encontrado. | 
**MSG21** | O tipo de saída é inválido. | 
**MSG24** | Para {campo} o CNS não foi encontrado no CADSUS. | 
**MSG26** | O CNES é obrigatório para produtos do tipo básico (B), especializado (E) e estratégico (S). | 
**MSG27** | O campo <nome do campo> é de preenchimento obrigatório quando o produto é do tipo especializado. | É necessário informar alguns campos de forma obrigatória para transmitir os dados de dispensação dos medicamentos do Componente Especializado da Assistência Farmacêutica (CEAF ). Verifique [aqui (AJUSTE)](WWW.SAUDE.GOV.BR) o dicionário de dados com os campos obrigatórios para os produtos do tipo 'E'.
**MSG28** | O CRM/UF do {campo} não foi encontrado. | 
**MSG29** | O CRM/UF do {campo} não foi encontrado. | 
**MSG30** | Para o item {item} o Número do procedimento não foi encontrado. | O código SIGTAP (Sistema de Gerenciamento da Tabela de Procedimentos, Medicamentos e OPM do SUS) enviado para o serviço foi consultado na base de dados do SIGTAP no Datasus e o mesmo não foi localizado. Verifique se o mesmo foi enviado com o dígito verificador. Consulte [aqui](http://sigtap.datasus.gov.br/ ) o código do procedimento correto.
**MSG31** | O usuário autenticado não tem acesso às requisições de Avaliação. | O serviço verificou que o usuário cadastrado no SCPA (Sistema de Cadastro e Permissão de Acesso do Ministério da Saúde) está vinculado a um município. Contudo, somente usuários com perfil estadual (vinculados a uma UF) no SCPA podem enviar dados de avaliação do Componente Especializado da Assistência Farmacêutica (CEAF).
**MSG33** | Para {campo} o CPF não foi encontrado na base de dados da Receita Federal. | 
**MSG34** | A Unidade de Dose informada é inválida. | 
**MSG37** | Parâmetros de data informados incorretamente. | O serviço verificou que foi informada apenas uma data ou que a data inicial é posterior a data inicial.
**MSG38** | Informe ao menos um parâmetro além do Ente Federativo na requisição. | O serviço verificou a necessidade de inclusão de algum filtro para realizar a exclusão dos registros.
**MSG39** | Para inclusão não deve ser informado o identificador do registro. | 
**MSG40** | Há óbito declarado para {campo} informado. | 
**MSG41** | O campo <nome do campo> é de preenchimento obrigatório quando o produto for a base de talidomida. | Na dispensação, os campos de notificação, cid-10 e blocos posologia, profissional dispensador, profissional prescritor serão obrigatórios quando o número do produto for “BR0272846U0042”, conforme RDC 11/2011.
**MSG42** | Para o {campo} os campos CNS/CPF e Número de registro profissional/UF não podem ser preenchidos simultaneamente e/ou não foram informados. | O profissional deve ser identificado pelo CNS/CPF ou então pelo número do Conselho/UF. Verifique o preenchimento dos campos.
**MSG43** | Identificador de envio múltiplo não encontrado. | 
**MSG44** | O Serviço {nome do portfólio} está indisponível. | O web service precisou realizar alguma validação em outro serviço (ex: CNS ou CNES) e o mesmo encontrava-se indisponível.
**MSG45** | Não é permitida a inclusão de mais de 60 itens. | O serviço aceita o envio de até 60 produtos para cada registro de Entrada, Posição de Estoque e Saída.
**MSG46** | Não é permitida a inclusão de mais de 20 itens. | O serviço aceita o envio de até 20 produtos para cada registro de Dispensação e Avaliação.
**MSG47** | Todos os itens informados possuem inconsistências, portanto, o registro não foi incluído. Verifique a lista de erros. | O serviço gerou inconsistência para todos os itens do registro. Dessa forma, as informações gerais do registro não foram salvas.
**MSG48** | Identificação do Distribuidor inválida. | 
**MSG50** | Identificação do Estabelecimento de Destino inválida. | 
**MSG51** | O ente federativo informado não é o mesmo do(s) dado(s) cadastrado(s). | O serviço verificou que ao ser realizada uma alteração, consulta ou exclusão o código do ente federativo informado foi diferente do registro cadastrado.
**MSG52** | Para inclusão não deve ser informado o identificador do item. | O código do item é o identificador gerado pelo serviço na operação de inclusão. Portanto, não deve constar nos parâmetros de entrada da operação de inclusão, apenas na alteração.
**MSG53** | Identificador do Item {código do item} não encontrado. | 
**MSG54** | O item {código do item} não pertence ao registro. | 
**MSG55** | Para {campo} é obrigatório informar no mínimo o CPF ou CNS. | 
**MSG57** | Para {campo} o CPF informado é diferente do CPF vinculado ao cartão. | 
**MSG58** | Para {campo} o CNS informado é diferente do CNS no CADSUS. | 
**MSG59** | Para o item {item} o CNPJ não consta no cadastro da Receita Federal. | 
**MSG60** | Para o item {item} o estabelecimento informado CNES não consta no cadastro da Receita Federal. | 

