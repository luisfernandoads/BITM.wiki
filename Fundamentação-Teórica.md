# Fundamentação Teórica

## Definição de Threat Modeling

*Threat Modeling* é uma prática estruturada de identificar e avaliar possíveis ameaças à segurança de um sistema, com o objetivo de determinar as medidas necessárias para mitigar essas ameaças. Essa técnica envolve a criação de modelos que representam as possíveis formas de ataque e a análise das vulnerabilidades existentes no sistema. *Threat Modeling* pode ser aplicado em várias etapas do ciclo de vida do desenvolvimento de software, desde a concepção até a manutenção

O conceito de *Threat Modeling* surgiu com a crescente necessidade de proteção contra ataques cibernéticos e falhas de segurança em sistemas de software. Nos anos 1990, as primeiras metodologias de modelagem de ameaças começaram a ser desenvolvidas, com foco em identificar pontos fracos em sistemas operacionais e redes. Com o avanço da tecnologia e a proliferação de aplicações web e móveis, a modelagem de ameaças evoluiu para incluir um escopo mais amplo de possíveis vetores de ataque. Empresas líderes em tecnologia, como Microsoft, contribuíram significativamente para a popularização e o desenvolvimento de metodologias estruturadas, como o STRIDE.

## Metodologias Comuns

Diversas metodologias de *Threat Modeling* foram desenvolvidas para auxiliar na identificação e mitigação de ameaças. Entre as mais reconhecidas estão:

### STRIDE

Desenvolvida pela Microsoft, a metodologia STRIDE categoriza as ameaças em seis tipos: *Spoofing* (falsificação), *Tampering* (adulteração), *Repudiation* (repúdio), *Information Disclosure* (divulgação de informações), *Denial of Service* (negação de serviço) e *Elevation of Privilege* (elevação de privilégio). Cada categoria aborda um aspecto específico da segurança e ajuda a identificar vulnerabilidades em diferentes componentes do sistema.

### DREAD

Também promovida pela Microsoft, a metodologia DREAD é usada para classificar e avaliar as ameaças com base em cinco critérios: *Damage potential* (potencial de dano), *Reproducibility* (reprodutibilidade), *Exploitability* (explorabilidade), *Affected users* (usuários afetados) e *Discoverability* (descobribilidade). Essa abordagem ajuda a priorizar as ameaças com base na gravidade e no impacto potencial.

### Attack Trees

A técnica de *Attack Trees* (Árvore de ataque) envolve a representação das possíveis maneiras pelas quais um sistema pode ser comprometido, organizando essas possibilidades em uma estrutura hierárquica semelhante a uma árvore. Cada ramo da árvore representa uma técnica de ataque específica e suas subcategorias, permitindo uma análise detalhada das possíveis ameaças e vulnerabilidades.

### PASTA

A metodologia PASTA (*Process for Attack Simulation and Threat Analysis*) é um processo de sete etapas que visa alinhar os objetivos de segurança com os objetivos de negócios, fornecendo uma análise abrangente das ameaças e simulando ataques para avaliar a resiliência do sistema.

### LINDDUN

Focada especificamente na privacidade, a metodologia LINDDUN identifica ameaças relacionadas à confidencialidade, integridade e disponibilidade dos dados. As ameaças são categorizadas em: *Linkability*, *Identifiability*, *Non-repudiation*, *Detectability*, *Disclosure of information*, *Unawareness*, e *Non-compliance*.

Estas metodologias fornecem uma base estruturada para a análise de ameaças, permitindo que os desenvolvedores e profissionais de segurança adotem uma abordagem proativa na proteção de sistemas de software.

[Próximo tópico](https://github.com/luisfernandoads/BITM/wiki/Desenvolvimento)