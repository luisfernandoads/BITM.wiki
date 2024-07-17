# INTRODUÇÃO

Em um mundo cada vez mais dependente de sistemas digitais, a segurança da informação tornou-se uma prioridade crítica para organizações de todos os tamanhos. Com o aumento das ameaças cibernéticas, há uma necessidade crescente de metodologias robustas que ajudem a identificar, analisar e mitigar riscos potenciais em sistemas de software. Uma dessas metodologias é o *Threat Modeling*, ou Modelagem de Ameaças, que oferece uma abordagem estruturada para entender e enfrentar os possíveis ataques cibernéticos.

O *Threat Modeling* é uma técnica que permite aos desenvolvedores e analistas de segurança identificar ameaças potenciais e vulnerabilidades em um sistema, além de planejar medidas de mitigação apropriadas. A modelagem de ameaças não só ajuda a identificar pontos fracos em sistemas existentes, mas também é uma ferramenta valiosa no design de novos sistemas, garantindo que a segurança seja integrada desde o início do desenvolvimento.

Existem várias metodologias de *Threat Modeling*, cada uma com suas próprias abordagens e técnicas. Algumas das mais conhecidas incluem STRIDE (*Spoofing*, *Tampering*, *Repudiation*, *Information Disclosure*, *Denial of Service*, e *Elevation of Privilege*), DREAD (*Damage potential*, *Reproducibility*, *Exploitability*, *Affected users*, *Discoverability*), e PASTA (*Process for Attack Simulation and Threat Analysis*). Cada metodologia tem suas vantagens e desvantagens, e a escolha da metodologia adequada pode depender de vários fatores, como o tipo de sistema, o contexto organizacional e os recursos disponíveis.

Esta revisão sistemática tem como objetivo fornecer uma visão abrangente sobre a modelagem de ameaças e suas metodologias, explorando suas características, vantagens, desvantagens, e aplicações práticas. Ao analisar a literatura existente, busca-se identificar as melhores práticas e recomendações para a implementação eficaz do *Threat Modeling*, oferecendo uma base sólida para pesquisadores e profissionais de segurança da informação.

A revisão será estruturada em três capítulos principais. No primeiro capítulo, serão discutidas as etapas e processos utilizados na revisão sistemática, bem como os critérios de inclusão e exclusão dos estudos selecionados. No segundo capítulo, será apresentada uma análise detalhada das metodologias de *Threat Modeling* encontradas na literatura, destacando suas principais características e aplicações. Finalmente, no terceiro capítulo, será feita uma síntese dos achados e recomendações para futuras pesquisas e práticas na área de modelagem de ameaças.

# Etapas do processo de revisão sistemática

Neste capítulo será abordado as etapas e processos utilizados na revisão sistemática a fim de encontrar, discutir e responder possíveis problemas que podem ser levados em consideração antes de escolher uma plataforma para o desenvolvimento de uma aplicação de geolocalização, bem como seus resultados ao longo do seu desenvolvimento.

## Identificação de Termos e Sinônimos

-   Threat Modeling
    -   Threat Modeling
    -   Threat Analysis
    -   Threat Identification

-   Security Modeling
    -   Security Modeling
    -   Security Risk Modeling

-   Cybersecurity Threats
    -   Cybersecurity Threats
    -   Information Security Threats

-   Risk Assessment
    -   Risk Assessment
    -   Risk Analysis

-   Performance Metrics
    -   Performance Metrics

-   Advantages
-   Disadvantages



## Metodologias Específicas

-   STRIDE
-   DREAD
-   PASTA
-   Trike
-   VAST
-   Attack Tree
-   OCTAVE

## Strings de Busca

As strings de busca podem ser construídas utilizando combinações desses termos e sinônimos. Por exemplo:

(\"Threat Modeling methodologies\" OR \"Comparison of Threat Modeling methods\" OR \"Evaluation of Threat Modeling frameworks\" OR \"Comparative analysis of Threat Modeling techniques\" OR \"Threat Modeling tools comparison\" OR \"STRIDE vs DREAD vs PASTA vs Trike vs VAST vs Attack Tree vs OCTAVE\")

Esses termos e sinônimos abrangem uma vasta gama de conceitos relacionados à modelagem de ameaças e suas metodologias, garantindo uma revisão sistemática abrangente e eficaz.

Perceba que é utilizado os parentes para agrupar palavras de uma mesma categoria podendo utilizar as palavras OR para ampliar as possibilidades de informações encontradas, enquanto o AND tem a função de limitar ou restringir os dados de uma consulta. Após essa análise, foi utilizado a mesma String em 5 bibliotecas de armazenamento de artigos (ACM, Springer, IEEE e Google Scholar) obtendo os seguintes resultados:


::: {#tab:resultados}

**Biblioteca** | **Artigos ou Papers encontrados**
---------------|-----------------------------------
Google Scholar | 343
ACM            | 23
Springer       | 28
IEEE           | 5
**TOTAL**      | **399**

: Bibliotecas

:::

Fonte: Autoria Própria

Vale ressaltar que esses números foram obtidos a partir de uma consulta no dia 14/07/2024, podendo ter variações em seus resultados em datas posteriores, outro elemento que vale ser informado é que para cada biblioteca, existem ferramentas de filtro distintas e não padronizados em seus mecanismos de busca o que garante, uma interação distinta, para uma busca mais refinada.

## Critérios de Inclusão



Em seguida, é criado formas de filtrar um pouco mais os dados obtidos, a fim de facilitar a localização de artigos mais relevantes ao tema pesquisado. Para isso é utilizado critérios que adicionam os artigos encontrados a uma base de dados própria do pesquisador. No caso em questão, foi utilizado os seguintes critérios:

-   Artigos publicados nos últimos 5 anos (2018 a 2024)
-   Estudos que comparam duas ou mais plataformas geoespaciais
-   Avaliação de desempenho, vantagens ou desvantagens das plataformas
-   Artigos publicados em inglês

## Critérios de Exclusão

Logo em seguida, é utilizados critérios que possam diminuir um pouco mais a quantidade de artigos para ser analisado pelo pesquisador. Neste caso, foram utilizados os 4 critérios abaixo para diminuir os artigos utilizados:

-   Artigos sem acesso ao texto completo
-   Estudos que não abordam diretamente a comparação das metodologias
-   Artigos que não fornecem métricas de desempenho
-   Publicações duplicadas

## Critérios de Qualidade

Com uma base menor, mas ainda grande, é utilizado os critérios de qualidade para medir de forma qualitativa o quão interessante e relevante é aquele artigo para o seu estudo. Neste caso foram utilizados 4 critérios de qualidade que podem ser vistos abaixo:

-   Estudos com metodologia clara e replicável
-   Inclusão de métricas de desempenho bem definidas
-   Amostras representativas e significativas
-   Estudos conduzidos por pesquisadores ou instituições reconhecidas na área

## Resultado

Como resultado foi encontrado 20 artigos para leitura que possuem alta qualidade de informação e relevância para o objetivo proposto inicialmente (Tabela [\[tab:articles\]](#tab:articles){reference-type="ref" reference="tab:articles"}).

Todos esses artigos, bem como o nome dos autores, links e outras informações sobre eles podem ser encontrados no item Referências Bibliográficas, ao final do texto.

# Artigos Selecionados

Nesta seção, são apresentados os principais métodos de modelagem de ameaças discutidos nos artigos selecionados: DREAD, PASTA e STRIDE. A maioria dos artigos revisados enfoca a aplicação e comparação desses métodos para melhorar a segurança de sistemas de software como pode ser visto na Tabela [2](#tab:metodologias-ameacas){reference-type="ref" reference="tab:metodologias-ameacas"}.



::: {#tab:metodologias-ameacas}

**Metodologia** | **ID's**
----------------|---------------------------------------------
Stride          | 1, 3, 4, 5, 6, 7, 9, 13, 14, 15, 16, 17, 18
Dread           | 3, 4, 5, 6, 7, 9, 13, 15, 16, 17
PASTA           | 3, 4, 6, 7, 8, 15, 16, 17, 18
Attack Tree     | 4, 13
GOTO            | 4, 13
Samira          | 2
LINDDUN         | 10, 17
APT             | 11, 12, 13, 15, 16, 17, 20
CORAS           | 14
OCTAVE          | 17
TRIKE           | 18, 19
VAST            | 18

: Metodologias de Ameaças e seus ID's

:::

Para um entendimento complementar sobre o Threat Modeling, é aconselhado a leitura de alguns artigos listados abaixo:

-   What Is Threat Modeling? - Cisco [@cisco].
-   What is threat modeling? - Synopsys [@synopsys].
-   Threat Modeling - OWASP [@owasp].
-   Threat Modeling - CONVISO [@conviso].
-   Threat Modelling and Analysis of Web Application Attacks [@awojana].
-   Threat Modeling: Designing for Security [@shostack2014threat].

## Modelos de Ameaça: DREAD, PASTA e STRIDE

**DREAD:** O modelo DREAD oferece uma abordagem simples e direta para avaliar ameaças. Ele se baseia em cinco categorias: Damage (Danos), Reproducibility (Reprodutibilidade), Exploitability (Explorabilidade), Affected Users (Usuários Afetados) e Discoverability (Descoberta). Esses parâmetros ajudam a priorizar ameaças com base em seu impacto potencial e facilidade de exploração. No entanto, algumas críticas apontam que o modelo pode simplificar demais o cenário de ameaças.

**STRIDE:** O modelo STRIDE adota uma abordagem holística para identificação de ameaças, considerando seis categorias principais: Spoofing (Falsificação), Tampering (Modificação), Repudiation (Repúdio), Information Disclosure (Divulgação de Informação), Denial of Service (Negativa de Serviço) e Elevation of Privilege (Elevação de Privilégio). Embora seja abrangente, o modelo STRIDE pode parecer complexo para iniciantes e exigir mais esforço para implementação completa.

**PASTA:** O modelo PASTA é conhecido por sua abordagem sistemática e orientada a processos. Ele divide o processo de análise de ameaças em sete etapas: Process (Processo), Assets (Ativos), Threats (Ameaças), Attack (Ataque), Mitigation (Mitigação), Impact (Impacto) e Validation (Validação). Esta metodologia visa garantir consistência e meticulosidade na análise de ameaças. No entanto, pode demandar mais tempo e recursos para implementação eficaz, além de exigir expertise específica.

## Resumo dos Modelos de Ameaça

Em resumo, o modelo STRIDE é eficaz para identificar e categorizar ameaças, enquanto o modelo DREAD é útil para medir a gravidade dessas ameaças, priorizando-as para mitigação. Por outro lado, o PASTA oferece uma abordagem estruturada e detalhada, garantindo consistência através de seu processo orientado. A escolha entre esses modelos depende das necessidades específicas da organização, do nível de complexidade desejado e dos recursos disponíveis para implementação.

# Conclusão

Este estudo investigou e comparou três modelos principais de modelagem de ameaças: DREAD, PASTA e STRIDE, conforme discutido no Capítulo 2. Cada modelo apresenta abordagens distintas para identificar, priorizar e mitigar ameaças de segurança em sistemas de software. A análise comparativa revelou que:



-   O modelo DREAD oferece uma metodologia direta para avaliação de ameaças, focando em cinco aspectos cruciais que ajudam na priorização de vulnerabilidades.
-   O modelo STRIDE adota uma abordagem abrangente, considerando seis categorias principais de ameaças, porém pode ser mais complexo de implementar devido à sua profundidade analítica.
-   O modelo PASTA destaca-se por sua estrutura orientada a processos, garantindo consistência na análise de ameaças, mas requer mais recursos e expertise para implementação.



A escolha do modelo de ameaça mais adequado depende das necessidades específicas da organização, do contexto operacional e dos recursos disponíveis. Cada modelo apresenta vantagens e desafios únicos, sendo essencial considerar esses aspectos ao decidir pela sua adoção.

Além de analisar os modelos de ameaça, este estudo identificou áreas para futuras pesquisas e práticas na modelagem de ameaças. Recomenda-se:

-   Investigar a aplicação de técnicas de inteligência artificial e aprendizado de máquina na melhoria da eficácia dos modelos de ameaça.
-   Desenvolver metodologias específicas para diferentes setores industriais, considerando os desafios e requisitos específicos de cada um.
-   Explorar a integração de novos parâmetros de avaliação de ameaças que possam capturar aspectos emergentes da cibersegurança, como ameaças persistentes avançadas (APTs).



Em síntese, a modelagem de ameaças desempenha um papel crucial na proteção proativa de sistemas de software contra ameaças cibernéticas. A compreensão aprofundada dos modelos discutidos neste estudo contribui para uma melhor preparação contra potenciais ataques, fortalecendo a segurança digital das organizações.

