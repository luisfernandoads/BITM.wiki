# Desenvolvimento

## Aplicação do Threat Modeling

A aplicação do *Threat Modeling* pode ser integrada em várias fases do ciclo de vida do desenvolvimento de software. Esta abordagem proativa começa na fase de concepção, onde os requisitos de segurança são definidos. Continuando na fase de *design*, modelos de ameaça são criados para identificar possíveis vulnerabilidades. Durante a implementação, o código é revisado para assegurar que as práticas de segurança são seguidas. Finalmente, na fase de testes, os modelos de ameaça são usados para guiar testes de penetração e outras atividades de verificação de segurança.

### Passos para Implementação

Os passos gerais para implementar *Threat Modeling* incluem:

1.  **Identificação de Ativos**: Determinar quais ativos (dados, componentes, sistemas) precisam ser protegidos.
2.  **Diagramação do Sistema**: Criar diagramas que representem os fluxos de dados e as interações entre os componentes do sistema.
3.  **Identificação de Ameaças**: Usar metodologias como STRIDE ou LINDDUN para identificar possíveis ameaças a cada componente do sistema.
4.  **Classificação de Ameaças**: Avaliar e priorizar as ameaças identificadas com base em critérios como impacto e probabilidade, utilizando metodologias como DREAD.
5.  **Mitigação de Ameaças**: Definir e implementar medidas de mitigação para as ameaças mais críticas.
6.  **Revisão e Atualização**: Revisar e atualizar continuamente o modelo de ameaças conforme o sistema evolui.

## Estudo de Caso

Para ilustrar a aplicação prática do *Threat Modeling*, considere um estudo de caso de uma aplicação web bancária. O processo de *Threat Modeling* para esta aplicação pode seguir os passos descritos anteriormente.

### Identificação de Ativos

Os ativos críticos incluem informações pessoais dos usuários, credenciais de login, dados de transações financeiras, e os servidores que hospedam a aplicação.

### Diagramação do Sistema

Um diagrama de fluxo de dados (DFD) é criado para mapear as interações entre os componentes, como o *frontend* da aplicação, o servidor *backend*, a base de dados, e os sistemas de terceiros como processadores de pagamento.

### Identificação de Ameaças

Utilizando a metodologia STRIDE, identifica ameaças como:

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

Um estudo de caso mais detalhado pode ser visto no repositório BITM (https://github.com/luisfernandoads/BITM/wiki) onde foi utilizado um cenário de Monitoramento de Ambiente (utilizando IoT) para Coleta e Transmissão de informações de Temperatura e Umidade (n sensores) possuindo um Servidor Local com um único usuário acessando os dados.

O sistema é composto por diversos componentes de hardware e software, cada um desempenhando funções específicas para garantir o monitoramento eficiente do ambiente. A seguir, detalharemos cada camada do sistema e suas respectivas funcionalidades

### Camadas e Componentes do Sistema

#### 1. Dispositivos

Os dispositivos são responsáveis por coletar dados ambientais e processá-los antes de transmiti-los para o gateway. A Tabela [1](#tab:Tabela 1: Componentes dos Dispositivos){reference-type="ref" reference="tab:Tabela 1: Componentes dos Dispositivos"} detalha os componentes e suas funcionalidades.

| ID | Recurso                       | Componente              | Funcionalidade                                                                                                                                                                      |
|----|-------------------------------|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1  | Sensor                        | DHT-22                  | Responsável por medir a temperatura e umidade do ar.                                                                                                                                |
| 2  | Microcontrolador              | ESP32 LoRa v3 heltec    | Processa os dados do sensor e envia as leituras para o gateway através do protocolo LoRa.                                                                                          |
| 3  | Software do Microcontrolador  | Plataforma Arduino      | Firmware responsável pela leitura dos dados do sensor e o envio através dos protocolos LoRa / MQTT para o gateway.                                                                 |


#### 2. Comunicação

A comunicação no sistema é feita de forma sem fio entre os dispositivos e o gateway. A Tabela [2](#tab:Tabela 2:Componentes de Comunicação ){reference-type="ref" reference="tab:Tabela 2:Componentes de Comunicação "} descreve o protocolo utilizado e sua funcionalidade.

| ID | Recurso                   | Componente   | Funcionalidade                                                                                     |
|----|---------------------------|--------------|----------------------------------------------------------------------------------------------------|
| 1  | Protocolo de Comunicação  | LoRa         | Responsável pela transmissão de dados sem fio entre dispositivo e gateway.                          |


#### 3. Gateway

O gateway recebe, processa e armazena os dados enviados pelos dispositivos. Ele também gerencia a comunicação com o sistema central. A Tabela [3](#tab:Tabela 3: Componentes do Gateway){reference-type="ref" reference="tab:Tabela 3: Componentes do Gateway"} lista os componentes do gateway e suas funções.

| ID | Recurso                          | Componente                              | Funcionalidade                                                                                                      |
|----|----------------------------------|-----------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| 1  | Hardware do Gateway               | Raspberry Pi 4 / Robocore LoRaWan        | Processamento dos dados obtidos pelo Gateway através da conexão LoRa.                                                |
| 2  | Sistema Operacional do Gateway    | Raspberry Pi OS                         | Sistema operacional baseado em Linux responsável por gerenciar o hardware e software.                                |
| 3  | Broker MQTT                      | Mosquitto                               | Gerencia os tópicos MQTT do sistema.                                                                                 |
| 4  | Ambiente de Execução              | Node.js                                 | Atua como interpretador da linguagem JavaScript.                                                                     |
| 5  | Software do Sistema do Gateway    | Aplicativo Node.js / Cliente MQTT.js    | Responsável pela comunicação entre o broker e o cliente MQTT, persistência dos dados no servidor MySQL e interface web com o cliente e o sistema de autenticação.                |
| 6  | Servidor Banco de Dados           | MySQL                                   | Sistema Gerenciador de Banco de Dados responsável por persistir as leituras enviadas pelo sensor e outros dados da aplicação.                                                     |


### Dependências Externas

Para o correto funcionamento do sistema, várias dependências externas precisam ser gerenciadas. A Tabela [4](#tab:Tabela 4: Dependências Externas){reference-type="ref" reference="tab:Tabela 4: Dependências Externas"} enumera essas dependências e os pontos de atenção associados a cada recurso.

| ID | Recurso                         | Dependência                                                                                         |
|----|---------------------------------|-----------------------------------------------------------------------------------------------------|
| 1  | Sensor                          | Manipulação das Leituras                                                                             |
| 2  | Dispositivo Microcontrolador    | Portas/Interface de comunicação                                                                      |
| 3  | Software do Microcontrolador    | Spoofing de comunicação                                                                              |
| 4  | Protocolo de Comunicação        | Criptografia, DDoS, Jamming e Man in the Middle                                                      |
| 5  | Hardware do Gateway             | Portas/Interface de comunicação                                                                      |
| 6  | Sistema Operacional do Gateway  | Autenticação / Acesso ao Sistema                                                                     |
| 7  | Broker MQTT                     | Autenticação e autorização/Criptografia/Injeção de mensagens                                         |
| 8  | Ambiente de Execução            | Falta de atualização e patches                                                                       |
| 9  | Software do Sistema do Gateway  | Interface Web / Login                                                                                |
| 10 | Servidor Banco de Dados         | SQL Injection                                                                                        |


### Pontos de Entrada e Saída

Os pontos de entrada e saída do sistema são vulnerabilidades potenciais que precisam ser monitoradas para garantir a segurança do sistema. As Tabelas [5](#tab:Tabela 5: Pontos de Entrada){reference-type="ref" reference="tab:Tabela 5: Pontos de Entrada"} e [6](#tab:Tabela 6: Pontos de Saída){reference-type="ref" reference="tab:Tabela 6: Pontos de Saída"} detalham esses pontos para cada recurso.

| ID | Recurso                          | Ponto de Entrada                      | Nível de Confiança |
|----|----------------------------------|---------------------------------------|--------------------|
| 1  | Sensor                           | Manipulação das Leituras              | 3, 4, 5, 12        |
| 2  | Dispositivo Microcontrolador     | Portas/Interface de comunicação       | 3, 4, 5, 12        |
| 3  | Software do Microcontrolador     | Spoofing de comunicação               | 2, 3, 5            |
| 4  | Protocolo de Comunicação         | Criptografia, DDoS, Jamming e Man in the Middle | 2, 3       |
| 5  | Hardware do Gateway              | Portas/Interface de comunicação       | 3, 4, 5            |
| 6  | Sistema Operacional do Gateway   | Autenticação / Acesso ao Sistema      | 2, 10              |
| 7  | Broker MQTT                      | Autenticação e autorização / criptografia / injeção de mensagens | 2, 6, 9    |
| 8  | Ambiente de Execução             | Falta de atualização e patches       | 1, 2, 7            |
| 9  | Software do Sistema do Gateway   | Interface Web / Login                 | 1, 2               |
| 10 | Servidor Banco de Dados          | SQL Injection                         | 1, 2, 8, 11        |


| ID | Recurso                          | Ponto de Saída                        |
|----|----------------------------------|---------------------------------------|
| 1  | Software do Sistema do Gateway    | Coleta de dados de erros/debug ativo   |
| 2  | Servidor Banco de Dados           | SQL Injection                         |


### Ativos e Níveis de Confiança

Os ativos do sistema incluem dados, informações e componentes de hardware e software que precisam ser protegidos. A Tabela [7](#tab:ativos){reference-type="ref" reference="tab:ativos"} lista esses ativos e seus níveis de confiança pode ser visto na Tabela [8](#tab:Tabela 8: Níveis de Confiança){reference-type="ref" reference="tab:Tabela 8: Níveis de Confiança"}.

| ID   | Nome                                           | Descrição                                                                                                         | Nível de Confiança             |
|------|-----------------------------------------------|-------------------------------------------------------------------------------------------------------------------|-------------------------------|
| 1    | Dados armazenados no SGBD                      | Dados armazenados no servidor de banco de dados                                                                    | 2, 8, 11                      |
| 1.1  | Dados dos sensores                             | Leitura dos Sensores Armazenados no sistema                                                                        | 2, 8                          |
| 2    | Dados e informações do software do sistema     | Login dos usuários e dados do sistema                                                                              | 1, 2, 9, 10, 11                |
| 2.1  | Informações de Login                           | Credenciais de login e sua senha                                                                                   | 1, 2, 9, 10, 11                |
| 2.2  | Dados dos sensores                             | Leitura dos Sensores Armazenados no sistema                                                                        | 1, 2                          |
| 2.3  | Código-Fonte do sistema                        | Código-Fonte do sistema contendo informações críticas da funcionalidade do sistema                                 | 2, 7                          |
| 3    | Dados e Informações do Broker                  | Informações críticas armazenadas no Broker                                                                         | 2, 6, 9                       |
| 3.1  | Autenticação do Broker                         | Senhas de autenticação do Broker                                                                                   | 2, 6, 9                       |
| 3.2  | Configurações do Broker                        | Arquivo de configurações do Broker - Mosquitto                                                                     | 2, 6, 9                       |
| 4    | Dados e informações do sistema operacional     | Informações e Arquivos do sistema operacional                                                                      | 2, 10                         |
| 4.1  | Autenticação do sistema operacional            | Informações de login do sistema operacional                                                                        | 2, 10                         |
| 4.2  | Arquivos e Configurações                       | Arquivos e configurações armazenados no sistema operacional                                                        | 2, 10                         |
| 4.3  | Controle do sistema operacional                | Controle do funcionamento do sistema operacional                                                                   | 2, 10                         |
| 5    | Hardware do Gateway                            | Ponto de acesso a invasão via hardware                                                                             | 3, 4, 5                       |
| 5.1  | Hardware Hacking                               | Acesso a portas de entrada de comunicação, módulos de comunicação, modificação do sistema visando Hardware Hacking | 3, 4, 5                       |
| 6    | Software do Firmware                           | Dump do firmware                                                                                                   | 2, 3, 5                       |
| 6.1  | Dump do firmware                               | Dump do firmware visando engenharia reversa e/ou modificação                                                       | 2, 3, 5                       |
| 7    | Hardware do Microcontrolador                   | Ponto de acesso a invasão via hardware                                                                             | 3, 4, 5, 12                   |
| 7.1  | Hardware Hacking                               | Acesso a portas de entrada de comunicação, módulos de comunicação, modificação do sistema visando Hardware Hacking | 3, 4, 5, 12                   |
| 7.2  | Firmware Tampering                             | Manipulação do Firmware armazenado na memória do microcontrolador                                                  | 3, 12                         |
| 7.3  | Spoofing nas portas de comunicação             | Manipulação das portas de comunicação via spoofing                                                                 | 3, 12                         |
| 8    | Sensores                                       | Manipulação dos sensores                                                                                           | 3, 4, 5, 12                   |
| 8.1  | Spoofing dos sensores                          | Falsificação das leituras                                                                                          | 3, 4, 5, 12                   |
| 8.2  | Hardware Hacking                               | Modificação dos sensores e/ou do seu firmware                                                                      | 3, 12                         |
| 9    | Comunicações                                   | Sobrecarga e distorção de sinais                                                                                   | 2, 3                          |
| 9.1  | Disponibilidade de Comunicações                | DDoS e Jamming do canal de comunicação LoRa                                                                        | 2, 3                          |
| 10   | Reputação do Sistema                           | Depreciação da reputação da organização                                                                            | 2, 3, 4, 5                    |
| 10.1 | Vazamento de dados                             | Roubo e apropriação de informações confidenciais                                                                   | 2, 3, 4, 5                    |
| 10.2 | Comprometer a integridade dos dados            | Sequestro e/ou corrompimento dos dados                                                                             | 2, 3, 4, 5                    |
| 10.3 | Danos legais e a reputação do sistema          | Vazamento de informações que comprometam a LGPD e a reputação da organização/sistema                               | 2, 3, 4, 5                    |

| ID   | Nome                                 | Descrição                                                                                       |
|------|--------------------------------------|-------------------------------------------------------------------------------------------------|
| 1    | Usuário do Sistema IoT               | Usuário com credenciais válidas para acessar o sistema IoT                                      |
| 2    | Administrador do Sistema de Software | Usuário/Desenvolvedor com acesso ao sistema de software (SO, SGBD, Broker, firmware, ambiente de execução e sistema web) |
| 3    | Administrador do Sistema de Hardware | Usuário/Desenvolvedor com acesso ao sistema de hardware (gateway, microcontrolador, sensor)    |
| 4    | Instalador do sistema                | Responsável por instalar/testar o sistema                                                        |
| 5    | Equipe de manutenção e suporte       | Responsáveis por executar manutenções e suporte ao usuário                                       |
| 6    | Processo do Broker                   | Processo que executa o Broker MQTT Mosquitto                                                      |
| 7    | Processo do Ambiente de Execução     | Processo que executa o Ambiente de Execução Node                                                 |
| 8    | Processo do Banco de Dados           | Processo que executa o SGBD MySQL                                                                |
| 9    | Conta do Broker                      | Informações de autenticação do Mosquitto                                                         |
| 10   | Conta do SO                          | Conta de usuário do Linux                                                                        |
| 11   | Conta do SGBD                        | Conta de usuário do MySQL                                                                        |
| 12   | Sistema Embarcado                    | Firmware executado no microcontrolador                                                           |


### DFD - Diagrama de Fluxo de Dados

Todas as informações coletadas permitem modelar a aplicação com precisão por meio de Diagramas de Fluxo de Dados (DFDs). Esses diagramas fornecem uma representação visual de como o aplicativo processa os dados, facilitando a compreensão do seu funcionamento.

Os DFDs mostram o fluxo lógico dos dados pelo aplicativo, identificando componentes críticos, como pontos de entrada e saída de dados e armazenamento. Eles destacam o movimento e o processamento dos dados na aplicação. Com uma estrutura hierárquica, os DFDs podem decompor a aplicação em subsistemas, esclarecendo o escopo geral no nível superior e detalhando processos específicos em iterações de nível inferior.

O sistema foi representado a partir de três diagramas de fluxo de dados. A Figura [1](#fig:diagrama-sistema-iot){reference-type="ref" reference="fig:diagrama-sistema-iot"} apresenta uma visão geral do sistema IoT proposto, contendo o subsistema do dispositivo do microcontrolador que recebe dados do ambiente e os envia através do canal de comunicação LoRa MQTT para o subsistema representando o Gateway, que interage com os usuários e administradores do sistema.

A Figura [2](#fig:diagrama-sistema-sensores){reference-type="ref" reference="fig:diagrama-sistema-sensores"} detalha o subsistema do dispositivo do microcontrolador descrito anteriormente. Nesta figura, o sistema do microcontrolador é dividido entre um processo representando um sensor que interage com os ambientes e transmite os dados coletados para um processo múltiplo representando o hardware do dispositivo microcontrolador e seu software/firmware correspondente, que transmite os dados através do canal de comunicação LoRa MQTT para o subsistema do Gateway.

Finalmente, a Figura [3](#fig:diagrama-sistema-gateway){reference-type="ref" reference="fig:diagrama-sistema-gateway"} detalha o subsistema do Gateway, composto por:

-   O processo múltiplo do Gateway, Sistema Operacional e Broker MQTT, que representa o subsistema principal do Gateway. Este recebe os dados do microcontrolador através do canal de comunicação LoRa MQTT e se comunica com o banco de dados.
-   O processo múltiplo do Banco de Dados, que recebe os dados do processo múltiplo do Gateway e os armazena no SGBD do sistema. Além disso, ele interage, enviando esses dados para o processo múltiplo do sistema do Web Site, e também recebe e trata requisições enviadas pelos usuários e administradores do Web Site.
-   O processo múltiplo do Web Site e ambiente de execução Node.JS, responsável por tratar as requisições dos usuários e administradores do sistema, lidar com os arquivos estáticos em disco e se comunicar com o banco de dados.

| ID   | Nome                                         | Descrição                                                                                                        | Nível de Confiança      |
|------|----------------------------------------------|------------------------------------------------------------------------------------------------------------------|-------------------------|
| 1    | Dados armazenados no SGBD                    | Dados armazenados no servidor de banco de dados                                                                  | 2, 8, 11                |
| 1.1  | Dados dos sensores                           | Leitura dos Sensores Armazenados no sistema                                                                      | 2, 8                    |
| 2    | Dados e informações do software do sistema   | Login dos usuários e dados do sistema                                                                            | 1, 2, 9, 10, 11         |
| 2.1  | Informações de Login                         | Credenciais de login e sua senha                                                                                 | 1, 2, 9, 10, 11         |
| 2.2  | Dados dos sensores                           | Leitura dos Sensores Armazenados no sistema                                                                      | 1, 2                    |
| 2.3  | Código-Fonte do sistema                      | Código-Fonte do sistema contendo informações críticas da funcionalidade do sistema                               | 2, 7                    |
| 3    | Dados e Informações do Broker                | Informações críticas armazenadas no Broker                                                                       | 2, 6, 9                 |
| 3.1  | Autenticação do Broker                       | Senhas de autenticação do Broker                                                                                 | 2, 6, 9                 |
| 3.2  | Configurações do Broker                      | Arquivo de configurações do Broker - Mosquitto                                                                   | 2, 6, 9                 |
| 4    | Dados e informações do sistema operacional   | Informações e Arquivos do sistema operacional                                                                    | 2, 10                   |
| 4.1  | Autenticação do sistema operacional          | Informações de login do sistema operacional                                                                      | 2, 10                   |
| 4.2  | Arquivos e Configurações                     | Arquivos e configurações armazenados no sistema operacional                                                      | 2, 10                   |
| 4.3  | Controle do sistema operacional              | Controle do funcionamento do sistema operacional                                                                 | 2, 10                   |
| 5    | Hardware do Gateway                          | Ponto de acesso a invasão via hardware                                                                           | 3, 4, 5                 |
| 5.1  | Hardware Hacking                             | Acesso a portas de entrada de comunicação, módulos de comunicação, modificação do sistema visando Hardware Hacking | 3, 4, 5                 |
| 6    | Software do Firmware                         | Dump do firmware                                                                                                 | 2, 3, 5                 |
| 6.1  | Dump do firmware                             | Dump do firmware visando engenharia reversa e/ou modificação                                                     | 2, 3, 5                 |
| 7    | Hardware do Microcontrolador                 | Ponto de acesso a invasão via hardware                                                                           | 3, 4, 5, 12             |
| 7.1  | Hardware Hacking                             | Acesso a portas de entrada de comunicação, módulos de comunicação, modificação do sistema visando Hardware Hacking | 3, 4, 5, 12             |
| 7.2  | Firmware Tampering                           | Manipulação do Firmware armazenado na memória do microcontrolador                                                | 3, 12                   |
| 7.3  | Spoofing nas portas de comunicação           | Manipulação das portas de comunicação via spoofing                                                               | 3, 12                   |
| 8    | Sensores                                     | Manipulação dos sensores                                                                                         | 3, 4, 5, 12             |
| 8.1  | Spoofing dos sensores                        | Falsificação das leituras                                                                                        | 3, 4, 5, 12             |
| 8.2  | Hardware Hacking                             | Modificação dos sensores e/ou do seu firmware                                                                    | 3, 12                   |
| 9    | Comunicações                                 | Sobrecarga e distorção de sinais                                                                                 | 2, 3                    |
| 9.1  | Disponibilidade de Comunicações              | DDoS e Jamming do canal de comunicação LoRa                                                                      | 2, 3                    |
| 10   | Reputação do Sistema                         | Depreciação da reputação da organização                                                                          | 2, 3, 4, 5              |
| 10.1 | Vazamento de dados                           | Roubo e apropriação de informações confidenciais                                                                 | 2, 3, 4, 5              |
| 10.2 | Comprometer a integridade dos dados          | Sequestro e/ou corrompimento dos dados                                                                           | 2, 3, 4, 5              |
| 10.3 | Danos legais e a reputação do sistema        | Vazamento de informações que comprometam a LGPD e a reputação da organização/sistema                           | 2, 3, 4, 5              |




| **ID** | **Nome**                               | **Descrição**                                                                                          |
|--------|----------------------------------------|--------------------------------------------------------------------------------------------------------|
| 1      | Usuário do Sistema IoT                 | Usuário com credenciais válidas para acessar o sistema IoT                                           |
| 2      | Administrador do Sistema de Software   | Usuário/Desenvolvedor com acesso ao sistema de software (SO, SGBD, Broker, firmware, ambiente de execução e sistema web) |
| 3      | Administrador do Sistema de Hardware   | Usuário/Desenvolvedor com acesso ao sistema de hardware (gateway, microcontrolador, sensor)           |
| 4      | Instalador do sistema                  | Responsável por instalar/testar o sistema                                                              |
| 5      | Equipe de manutenção e suporte         | Responsáveis por executar manutenções e suporte ao usuário                                            |
| 6      | Processo do Broker                     | Processo que executa o Broker MQTT Mosquitto                                                           |
| 7      | Processo do Ambiente de Execução       | Processo que executa o Ambiente de Execução Node                                                      |
| 8      | Processo do Banco de Dados             | Processo que executa o SGBD MySQL                                                                      |
| 9      | Conta do Broker                        | Informações de autenticação do Mosquitto                                                               |
| 10     | Conta do SO                            | Conta de usuário do Linux                                                                              |
| 11     | Conta do SGBD                          | Conta de usuário do MySQL                                                                              |
| 12     | Sistema Embarcado                      | Firmware executado no microcontrolador                                                                  |


![Diagrama de Fluxo de Dados do Sistema IOT, VIsão Geral](sistema.pdf){#fig:diagrama-sistema-iot width="1\\linewidth"}
![Diagrama de sistema de sensores](dispositivo.pdf){#fig:diagrama-sistema-sensores width="1\\linewidth"}
![Diagrama de sistema de Gateway](gateway.pdf){#fig:diagrama-sistema-gateway width="1\\linewidth"}

### Identificação de ameaças com STRIDE

Baseado neste cenário de Monitoramento de Ambiente para Coleta e Transmissão de informações de Temperatura e Umidade (n sensores) possuindo um Servidor Local com um único usuário acessando os dados.

Foi feita uma listagem de todos os componentes que compõem o cenário estudado. Com base nesses elementos, definiu-se a qual camada cada componente pertence, além de uma descrição de sua funcionalidade no contexto e seu nome técnico.

Após essa análise, foram identificados os componentes cujas necessidades de melhoria não dependem da equipe de projeto, mas sim de circunstâncias externas, como a implementação de determinadas funcionalidades ou recursos de segurança pelo fabricante do produto.

Aplicando a metodologia STRIDE a lista de ativos foi obtida a seguinte Tabela [9](#tab:Lista de ameaças STRIDE){reference-type="ref" reference="tab:Lista de ameaças STRIDE"} lista de ameaças relacionando o tipo de ameaça com os pontos de entrada e controles de segurança para a sua mitigação.

| Tipo                    | Pontos de Entrada                                                                                                                                                                                                                                                                                   | Controle de Segurança |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| Spoofing                | Dados armazenados no SGBD, Dados e informações do software do sistema, Dados e Informações do Broker, Dados e informações do sistema operacional, Sensores, Comunicações                                                                                                                                                                                  | Autenticação          |
| Tampering               | Dados armazenados no SGBD, Dados e informações do software do sistema, Dados e Informações do Broker, Dados e informações do sistema operacional, Hardware do Gateway, Software do Firmware, Hardware do Microcontrolador, Sensores, Comunicações, Reputação do Sistema                                                                                | Integridade           |
| Repudiation             | Dados armazenados no SGBD, Dados e informações do software do sistema, Dados e Informações do Broker, Dados e informações do sistema operacional, Hardware do Gateway, Software do Firmware, Hardware do Microcontrolador, Sensores, Comunicações, Reputação do Sistema                                                                                  | Não Repúdio           |
| Information disclosure  | Dados armazenados no SGBD, Dados e informações do software do sistema, Dados e Informações do Broker, Dados e informações do sistema operacional, Hardware do Gateway, Software do Firmware, Hardware do Microcontrolador, Sensores, Comunicações, Reputação do Sistema                                                                                | Confidencialidade     |
| Denial of service       | Comunicações                                                                                                                                                                                                                                                                                       | Disponibilidade       |
| Elevation of privilege  | Dados armazenados no SGBD, Dados e informações do software do sistema, Dados e Informações do Broker, Dados e informações do sistema operacional, Comunicações                                                                                                                                                                                                  | Autorização           |


### Análise e classificação de ameaças com DREAD

Finalmente, chegou-se a uma lista de ativos que devem ser protegidos. Utilizando o método DREAD, as ameaças foram classificadas com base no potencial de dano, reprodutibilidade, explorabilidade, número de usuários afetados e detectabilidade. Iniciando com ameaças de pontuação mais alta, estas devem ser priorizadas em relação às subsequentes, garantindo a mitigação eficaz das ameaças. Esse processo também serve para revisão e atualização contínua das ameaças, à medida que o sistema adquire novas funcionalidades e atualizações. O modelo de ameaças é revisado periodicamente e atualizado para refletir essas mudanças e novas possíveis ameaças.

A partir das ameaças identificadas foi utilizada a metodologia DREAD para analisar os seu impacto e classificar o seu risco gerando a seguinte Tabela [10](#tab:Análise e classificação de ameaças DREAD){reference-type="ref" reference="tab:Análise e classificação de ameaças DREAD"}.

| Ameaça aos recursos                               | D   | R   | E   | A   | D   | Total |
|----------------------------------------------------|-----|-----|-----|-----|-----|-------|
| Reputação do Sistema                              | 5   | 10  | 10  | 10  | 10  | 45    |
| Comunicações                                      | 7   | 10  | 10  | 8   | 10  | 45    |
| Dados dos sensores                                | 8   | 10  | 10  | 10  | 4   | 42    |
| Hardware dos Sensores                             | 6   | 10  | 10  | 4   | 10  | 40    |
| Dados e informações do sistema operacional        | 10  | 2   | 3   | 10  | 2   | 27    |
| Dados e informações do software do sistema web    | 8   | 3   | 3   | 10  | 2   | 26    |
| Código-Fonte do sistema                           | 10  | 3   | 3   | 8   | 2   | 26    |
| Informações de Login do software do sistema web   | 1   | 8   | 9   | 6   | 1   | 25    |
| Dados armazenados no SGBD                         | 7   | 3   | 3   | 8   | 2   | 23    |
| Software do Firmware                              | 9   | 1   | 1   | 10  | 1   | 22    |
| Dados e Informações do Broker                     | 2   | 2   | 3   | 10  | 2   | 19    |
| Hardware do Gateway                               | 8   | 2   | 1   | 2   | 1   | 14    |
| Hardware do Microcontrolador                      | 8   | 2   | 1   | 2   | 1   | 14    |


### Contramedidas e Mitigação

A partir das análises com as metodologia STRIDE e DREAD foi produzida a seguinte Tabela [11](#tab:Contramedidas e Mitigação){reference-type="ref" reference="tab:Contramedidas e Mitigação"} com as tecnicas de contramedidas e mitigação. Estas podem ser classificadas em:

Ameaças não mitigadas são aquelas que não possuem contramedidas eficazes e representam vulnerabilidades que podem ser exploradas completamente, resultando em impactos significativos.

Ameaças parcialmente mitigadas são aquelas que foram abordadas por uma ou mais contramedidas, reduzindo a sua exploração potencial, o que resulta em impactos limitados caso sejam exploradas.

Ameaças totalmente mitigadas são aquelas para as quais foram implementadas contramedidas adequadas, eliminando efetivamente as vulnerabilidades e minimizando o risco de exposição a ameaças.

Esses critérios podem ser utilizados para definir um perfil de ameaça.

| Vulnerabilidade                                | Ameaças                                           | Técnicas de Mitigação                      |
|-------------------------------------------------|---------------------------------------------------|--------------------------------------------|
| Reputação do Sistema                            | Negação de serviço, Repúdio                       | Trilhas de auditoria, Qualidade do serviço |
| Comunicações                                   | Negação de serviço                                | Filtragem, Limitação, Qualidade do serviço |
| Dados dos sensores                             | Spoofing dos sensores, Adulteração de dados       | Autenticação apropriada, Hashes, MACs      |
| Hardware dos Sensores                          | Hardware Hacking                                  | Proteja fisicamente o hardware             |
| Dados e informações do sistema operacional     | Adulteração de dados, Divulgação de informação    | Hashes, Criptografia                      |
| Dados e informações do software do sistema web | Adulteração de dados, Divulgação de informação    | Assinaturas digitais, Proteja segredos    |
| Código-Fonte do sistema                        | Adulteração de dados, Divulgação de informação    | Assinaturas digitais, Criptografia         |
| Informações de Login do software do sistema web| Falsificação de identidade                        | Autenticação apropriada                    |
| Dados armazenados no SGBD                      | Adulteração de dados, Divulgação de informação    | Autorização apropriada, Criptografia       |
| Software do Firmware                           | Adulteração de dados                              | Assinaturas digitais                       |
| Dados e Informações do Broker                  | Adulteração de dados, Divulgação de informação    | Hashes, Criptografia                       |
| Hardware do Gateway                            | Hardware Hacking                                  | Proteja fisicamente o hardware             |
| Hardware do Microcontrolador                   | Hardware Hacking                                  | Proteja fisicamente o hardware             |

