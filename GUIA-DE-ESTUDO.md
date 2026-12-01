# Relatórios e Colaboradores
## Desenvolvimento
Reaproveitamos Gradle, segurança JWT, Eureka e Docker da Farmácia. Criamos entidades, DTOs, repositories, services e controllers específicos. Colaborador guarda nome, cargo, especialidade, status e ID opcional do usuário. Não guarda senha. O ID não é validado remotamente. Relatório guarda tipo, período, total, horário e usuário; consulta APIs por DiscoveryClient, usando RestClient e encaminhando JWT. Não acessa bancos alheios. Datas são aplicáveis apenas a pacientes e atendimentos. Não soma unidades de estoque, conta registros. Não há painel consolidado único.
## Fala — Colaboradores
O serviço separa dados profissionais da autenticação. O controller recebe cadastro e consulta, o DTO valida campos, o service verifica duplicidade de vínculo e o repository persiste em H2. A inativação preserva o registro. O Eureka permite localizar o serviço.
## Fala — Relatórios
O serviço consulta os outros serviços pelo Eureka e encaminha o token do administrador. Conta registros, filtra datas quando disponíveis e salva apenas o resumo no banco próprio. Se a origem falhar, retorna erro em vez de registrar zero. A Gateway encaminha a requisição.
## Perguntas
1. Por que separar usuários e colaboradores? Autenticação e cadastro profissional são responsabilidades distintas.
2. Por que DTO? Define o contrato da API e valida entradas.
3. Por que H2 separado? Independência de persistência.
4. Como localizar serviços? DiscoveryClient consulta Eureka.
5. Como autenticar chamadas? Encaminhar JWT válido.
6. O que acontece se a origem falhar? HTTP 502 ou 503.
7. Por que inativar? Preservar histórico.
8. O vínculo garante usuário existente? Não; precisa validação adicional.
9. Por que não consultar outro banco? Evitar acoplamento.
10. Como testar? Executar Gradle e usar Postman com token administrador.
## Exercícios
Adicionar filtro de ativos; testar vínculo duplicado; testar intervalo invertido; desligar serviço de origem e verificar erro. Testes ainda não executados.
