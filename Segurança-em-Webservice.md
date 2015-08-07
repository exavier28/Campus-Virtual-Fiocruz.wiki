
Construir Web Services seguros implica em entender as ameaças em que os serviços estão expostos e ter definido qual nível de segurança deve ser alcançado. A maneira mais eficaz de se implementar segurança em aplicações é estar em consonância com os princípios, padrões e práticas. Os impactos negativos de uma falha de segurança podem comprometer os dados confidênciais, ceder acesso não autorizado e até mesmo comprometer a reputação e confiabilidade da instituição.

Para prover a autenticação de chaves e o gerenciamento de certificados será utilizando XML Key Management  Specification  (XKMS  2.0)

A função de validação de requisições irá verificar:

> 1. Id único para cada sistema. Se o sistema não tiver um id, ele deverá ser criado via código com até 250 caracteres;
2. Verificação de Ip de acesso. Apenas um Ip Cadastrado no Webserviçe terá suas solicitações respondidas;
3. Verificação de chave pública compatível com cadastro no webservice;

A validação retorna dois parâmetro:
> 1. Validação: true, false;
> 2. Permissão:0-Nada;1-leitura;2-escrita;

Fonte: https://www.governoeletronico.gov.br/biblioteca/arquivos/seguranca-em-web-services

Documentação: http://www.w3.org/TR/xkms2