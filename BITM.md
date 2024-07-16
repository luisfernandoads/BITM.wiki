# BITM - Basic IoT Threat Modeling

Aqui está o conteúdo do documento convertido para Markdown:

---

# Arquitetura do Sistema de sensoriamento ambiental IoT

| Camada       | Recurso                  | Componente                     | Funcionalidade                                                                 |
|--------------|--------------------------|--------------------------------|--------------------------------------------------------------------------------|
| Dispositivo  | Sensor                   | DHT-22                         | Responsável por medir a temperatura e umidade do ar.                            |
| Dispositivo  | Dispositivo Microcontrolador | ESP32 LoRa v3 heltec        | Responsável por processar os dados do sensor e enviar as leituras para o gateway através do protocolo LoRa. |
| Dispositivo  | Software do Microcontrolador | Plataforma Arduino         | Firmware responsável pela leitura dos dados do sensor e o envio através dos protocolos LoRa / MQTT / para o gateway. |
| Comunicação  | Protocolo de Comunicação | LoRa                           | Responsável pela transmissão de dados sem fio entre dispositivo e gateway.      |
| Gateway      | Hardware do Gateway      | Raspberry Pi 4 / Robocore LoRaWan | Responsável pelo processamento dos dados obtidos pelo Gateway através da conexão LoRa. |
| Gateway      | Sistema Operacional do Gateway | Raspberry Pi OS            | Sistema operacional baseado em Linux responsável por gerenciar o hardware e software. |
| Gateway      | Broker MQTT              | Mosquitto                      | Responsável por gerenciar os tópicos MQTT do sistema.                           |
| Gateway      | Ambiente de Execução     | Node.js                        | Atua como interpretador da linguagem Javascript.                                |
| Gateway      | Software do Sistema do Gateway | Aplicativo Node.js / Cliente MQTT.js | Aplicativo responsável pela comunicação entre o broker e o cliente MQTT / Persistência dos dados no servidor MySQL / Interface Web com o cliente e o sistema de autenticação. |
| Gateway      | Servidor Banco de Dados  | MySQL                          | Sistema Gerenciador de Banco de Dados responsável por persistir as leituras enviadas pelo sensor e outros dados da aplicação. |

## Dependências Externas:

| Recurso                        |
|--------------------------------|
| Sensor                         |
| Dispositivo Microcontrolador   |
| Protocolo de Comunicação       |
| Hardware do Gateway            |
| Sistema Operacional do Gateway |
| Broker MQTT                    |
| Ambiente de Execução           |
| Servidor Banco de Dados        |

## Pontos de Entrada:

| Recurso                    | Ponto de Entrada                         |
|----------------------------|------------------------------------------|
| Sensor                     | Manipulação das Leituras                 |
| Dispositivo Microcontrolador | Portas/ Interface de comunicação        |
| Software do Microcontrolador | Spoofing de comunicação                 |
| Protocolo de Comunicação   | Criptografia DDoS Jamming e Man in the Middle |
| Hardware do Gateway        | Portas/Interface de comunicação          |
| Sistema Operacional do Gateway | Autenticação / Acesso ao Sistema    |
| Broker MQTT                | Autenticação e autorização/ criptografia / injeção de mensagens |
| Ambiente de Execução       | Falta de atualização e patches           |
| Software do Sistema do Gateway | Interface Web / Login                 |
| Servidor Banco de Dados    | SQL Injection                            |

## Pontos de Saída:

| Recurso                    | Ponto de Saída                           |
|----------------------------|------------------------------------------|
| Software do Sistema do Gateway | Coleta de dados de erros/debug ativo |
| Servidor Banco de Dados    | SQL Injection                            |

## Ativos:

| ID  | Nome                                 | Descrição                                                      | Nível de Confiança |
|-----|--------------------------------------|----------------------------------------------------------------|--------------------|
| 1   | Dados armazenados no SGBD            | Dados armazenados no servidor de banco de dados                |                    |
| 1.1 | Dados dos sensores                   | Leitura dos Sensores Armazenados no sistema                    |                    |
| 2   | Dados e informações do software do sistema | Login dos usuários e dados do sistema                      |                    |
| 2.1 | Informações de Login                 | Credenciais de login e sua senha                               |                    |
| 2.2 | Dados dos sensores                   | Leitura dos Sensores Armazenados no sistema                    |                    |
| 2.3 | Código-Fonte do sistema              | Código-Fonte do sistema contendo informações críticas da funcionalidade do sistema |                    |
| 3   | Dados e Informações do Broker        | Informações críticas armazenadas no Broker                     |                    |
| 3.1 | Autenticação do Broker               | Senhas de autenticação do Broker                               |                    |
| 3.2 | Configurações do Broker              | Arquivo de configurações do Broker - Mosquitto                 |                    |
| 4   | Dados e informações do sistema operacional | Informações e Arquivos do sistema operacional              |                    |
| 4.1 | Autenticação do sistema operacional  | Informações de login do sistema operacional                    |                    |
| 4.2 | Arquivos e Configurações             | Arquivos e configurações armazenados no sistema operacional    |                    |
| 4.3 | Controle do sistema operacional      | Controle do funcionamento do sistema operacional               |                    |
| 5   | Hardware do Gateway                  | Ponto de acesso a invasão via hardware                         |                    |
| 5.1 | Hardware Hacking                     | Acesso a portas de entrada de comunicação módulos de comunicação modificação do sistema visando Hardware Hacking |                    |
| 6   | Software do Firmware                 | Dump do firmware                                               |                    |
| 6.1 | Dump do firmware                     | Dump do firmware visando engenharia reversa e/ou modificação   |                    |
| 7   | Hardware do Microcontrolador         | Ponto de acesso a invasão via hardware                         |                    |
| 7.1 | Hardware Hacking                     | Acesso a portas de entrada de comunicação módulos de comunicação modificação do sistema visando Hardware Hacking |                    |
| 7.2 | Firmware Tampering                   | Manipulação do Firmware armazenado na memória do microcontrolador |                    |
| 7.3 | Spoofing nas portas de comunicação   | Manipulação das portas de comunicação via spoofing             |                    |
| 8   | Sensores                             | Manipulação dos sensores                                       |                    |
| 8.1 | Spoofing dos sensores                | Falsificação das leituras                                      |                    |
| 8.2 | Hardware Hacking                     | Modificação dos sensores e/ou do seu firmware                  |                    |
| 9   | Comunicações                         | Sobrecarga e distorção de sinais                               |                    |
| 9.1 | Disponibilidade de Comunicações      | DDoS e Jamming do canal de comunicação LoRa                    |                    |
| 10  | Reputação do Sistema                 | Depreciação da reputação da organização                        |                    |
| 10.1 | Vazamento de dados                  | Roubo e apropriação de informações confidenciais               |                    |
| 10.2 | Comprometer a integridade dos dados | Sequestro e/ou corrompimento dos dados                         |                    |
| 10.3 | Danos legais e a reputação do sistema | Vazamento de informações que comprometam a LGPD e a reputação da organização/sistema |                    |

## Níveis de Confiança

| ID  | Nome                            | Descrição                                                                 |
|-----|---------------------------------|--------------------------------------------------------------------------|
| 1   | Usuário do Sistema IoT          | Usuário com credenciais válidas para acessar o sistema IoT                |
| 2   | Administrador do Sistema de Software | Usuário/Desenvolvedor com acesso ao sistema de software (SO SGBD Broker firmware ambiente de execução e sistema web) |
| 3   | Processo do Broker              | Processo que executa o Broker MQTT Mosquitto                              |
| 4   | Processo do Ambiente de Execução | Processo que executa o Ambiente de Execução Node                          |
| 5   | Processo do Banco de Dados      | Processo que executa o SGBD MySQL                                         |
| 6   | Conta do SGBD                   | Conta de usuário do MySQL                                                 |
| 7   | Conta do SO                     | Conta de usuário do Linux                                                 |
| 8   | Conta do Broker                 | Informações de autenticação do Mosquitto                                  |
| 9   | Sistema Embarcado               | Firmware executado no microcontrolador                                    |
| 10  | Administrador do Sistema de Hardware | Usuário/Desenvolvedor com acesso ao sistema de hardware (gateway microcontrolador sensor) |
| 11  | Instalador do sistema           | Responsável por instalar/testar o sistema                                 |
| 12  | Equipe de manutenção e suporte  | Responsáveis por executar manutenções e suporte ao usuário                |