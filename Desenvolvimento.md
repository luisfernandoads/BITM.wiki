# Desenvolvimento

## Aplicação do Threat Modeling

A aplicação do *Threat Modeling* pode ser integrada em várias fases do ciclo de vida do desenvolvimento de software. Esta abordagem proativa começa na fase de concepção, onde os requisitos de segurança são definidos. Continuando na fase de *design*, modelos de ameaça são criados para identificar possíveis vulnerabilidades. Durante a implementação, o código é revisado para assegurar que as práticas de segurança são seguidas. Finalmente, na fase de testes, os modelos de ameaça são usados para guiar testes de penetração e outras atividades de verificação de segurança.

### Passos para Implementação

Os passos gerais para implementar *Threat Modeling* incluem:

1.  **Identificação de Ativos**: Determinar quais ativos (dados, componentes, sistemas) precisam ser protegidos.

2.  **Diagramação do Sistema**: Criar diagramas que representem os fluxos de dados e as interações entre os componentes do sistema.

3.  **Identificação de Ameaças**: Usar metodologias como STRIDE ou LINDDUN para identificar possíveis ameaças a cada componente do sistema.

4.  **Classificação de Ameaças**: Avaliar e priorizar as ameaças identificadas com base em critérios como impacto e probabilidade, utilizando metodologias como DREAD.

5.  **Mitigação de Ameaças**: Definir e implementar medidas de mitigação ara as ameaças mais críticas.

6.  **Revisão e Atualização**: Revisar e atualizar continuamente o modelo de ameaças conforme o sistema evolui.

## Estudo de Caso

Para ilustrar a aplicação prática do *Threat Modeling*, considere um estudo de caso de uma aplicação web bancária. O processo de *Threat Modeling* para esta aplicação pode seguir os passos descritos anteriormente.



### Identificação de Ativos



Os ativos críticos incluem informações pessoais dos usuários, credenciais de login, dados de transações financeiras, e os servidores que hospedam a aplicação.



### Diagramação do Sistema



Um diagrama de fluxo de dados (DFD) é criado para mapear as interações entre os componentes, como o *frontend* da aplicação, o servidor *backend*, a base de dados, e os sistemas de terceiros como processadores de pagamento.



### Identificação de Ameaças



Utilizando a metodologia STRIDE, identificamos ameaças como:



-   *Spoofing*: Ameaças relacionadas à falsificação de identidade, como ataques de phishing.
-   *Tampering*: Ameaças de adulteração de dados, como a manipulação de transações financeiras.
-   *Repudiation*: Ameaças que dificultam a rastreabilidade das ações dos usuários.
-   *Information Disclosure*: Vazamento de dados sensíveis, como informações pessoais e financeiras.
-   *Denial of Service*: Ataques que visam *indisponibilizar* a aplicação, como ataques DDoS.
-   *Elevation of Privilege*: Ameaças que permitem a elevação não autorizada de privilégios, como a obtenção de direitos administrativos.

### Classificação de Ameaças

Usando DREAD, as ameaças são classificadas de acordo com o potencial de dano, reprodutibilidade, explorabilidade, número de usuários afetados e detectabilidade. As ameaças com pontuações mais altas são priorizadas para mitigação.

### Mitigação de Ameaças

Para mitigar as ameaças identificadas, medidas como autenticação multifatorial, criptografia de dados em trânsito e em repouso, registro e monitoramento de atividades, e testes de penetração regulares são implementadas.

### Revisão e Atualização

Conforme a aplicação evolui com novas funcionalidades e atualizações, o modelo de ameaças é revisado e atualizado para refletir as mudanças e novas possíveis ameaças.

Um estudo de caso mais detalhado pode ser visto no repositório [BITM-Wiki](https://github.com/luisfernandoads/BITM/wiki) onde foi utilizado um cenário de Monitoramento de Ambiente (utilizando IoT) para Coleta e Transmissão de informações de Temperatura e Umidade (n sensores) possuindo um Servidor Local com um único usuário acessando os dados.