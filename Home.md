<tbody style="width: 25%; border: 2px solid black;">
        <tr>
            <td>
             <img
               src=https://github.com/radamesp7/UnoEngenharia-I-2023/blob/main/BRASAO_UNO_AZUL.png align=right
             width="70"
             height="85" />
            </td>
        </tr>
        <tr>
  </tbody> 

# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ 
# ESCOLA POLITÉCNICA
                                                                                                                        
# Título: "_SISTEMA DE TREINAMENTO E NUTRIÇÃO - SMSF - Sistema de treinamento e nutrição alimentar - STNA_"
# Equipe (engenheiro e desenvolvedores):   
 Anderson Antunes,
 Eduardo Tomazeli,
 Leonardo Ribeiro,
 Carlos Alberto,
 Joao Pedro,
 Arthur Emanuel
## Chapecó, 09 de outubro de 2023.       

# 1. Introdução   
## 1. 1. Resumo do Projeto (Descrição textual)  
## 1. 1. 1. Descrição Textual.
SISTEMA MULTIPLATAFORMA DE SAÚDE FÍSICA- SMSF e Sistema de treinamento e nutrição alimentar : o sistema inicia quando o usuário realiza cadastro na plataforma, onde ele terá acesso a planos de sua escolha, onde ira optar por uma opção ou demais, após escolhes os planos, irá retornar a descrição de cada plano escolhido com seus respectivos requisitos.  

# 1. 2. Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de software)       

Uma combinação de Python, JavaScript e Ruby on Rails para desenvolver aplicativo web abrangente e escalável.

Hardware necessário: Um computador com capacidade de 16 a 32 GB de RAM, 256GB de SSD, I7, com Acesso a Internet e a virtualuização AWS.

Python:
> IDE: Visual Studio Code ou Jupyter Notebook. Frameworks: Django, para desenvolvimento web. Gerenciador de pacotes: pip e virtualenv para gerenciar dependências e ambientes virtuais. Banco de dados: MySQL para produção. 

JavaScript:

> IDE: Visual Studio Code. Frameworks: React para desenvolvimento de interfaces de usuário interativas. Gerenciador de pacotes: npm (Node Package Manager) para gerenciar dependências. Banco de dados: MySQL.

Ruby on Rails:

> IDE: RubyMine e Visual Studio Code. Framework: Ruby on Rails para desenvolvimento web. Gerenciador de pacotes: Bundler para gerenciar as dependências do projeto. Banco de dados: MySQL, para ambiente de produção    

Desenvolvedor/es: Desenvolvedor Full Stack, Desenvolvedor Mobile, Desenvolvedor de Banco de Dados, Gerente de Projeto, Engenheiro-Arquiteto de Software, Analista de Testes, com único desenvolvedor assumindo estes múltiplos papéis.

# 1.3 Plataforma de operação (O equipamento do cliente/usuário do sistema)     

1. Operação em Computadores:
> Hardware: Processador Intel Core i5, 8 GB de RAM, disco rígido de 500 GB. Sistema Operacional: Windows 10, macOSX, Ubuntu Linux. Navegador Web: Google Chrome, Mozilla Firefox, Microsoft Edge. Banco de Dados: MySQL. Linguagens de Programação: Python, JavaScript, Ruby. Frameworks e Bibliotecas: Django (Python), React (JavaScript), Ruby on Rails (Ruby).

2. Operação para Dispositivos Móveis:
> Hardware: Processador Qualcomm Snapdragon, 4 GB de RAM, armazenamento interno de 64 GB. Sistema Operacional: Android, iOS. Navegador Web: Google Chrome, Safari. Banco de Dados: SQLite. Linguagens de Programação: Python, JavaScript, Ruby. Frameworks e Bibliotecas: Django (Python), React Native (JavaScript), RubyMotion (Ruby).

3. Operação para Servidores Web:
> Hardware: Servidores em nuvem. Sistema Operacional: Linux Ubuntu Server. Servidor Web: Nginx, Apache. Banco de Dados: MySQL. Linguagens de Programação: Python, JavaScript, Ruby. Frameworks e Bibliotecas: Django (Python), Node.js (JavaScript), Ruby on Rails (Ruby). A plataforma de operação deve ser suficiente para atender a uma variedade de dispositivos, garantindo a acessibilidade e a usabilidade do sistema para o maior número possível de usuários.  

## 1.4	Definições e siglas (quaisquer siglas utilizadas no domínio, do vocabulário do usuário)
```diff
- Descreve-se aqui a definição de todas as siglas, abreviações e termos usados.
```

## 1.5	Perspectiva do produto

### 1.5.1	Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)
```diff
- Identificam-se aqui os modos requeridos de operação, tais como: Back-End-Front-End, Móvel, Stand-Alone, ...
```

**Modo de operação baseado em interface gráfica de usuário (GUI):** o sistema é acessado por meio de uma interface gráfica interativa, como botões, menus e janelas. Exemplo: selecionar itens do menu, fazer pedidos e visualizar o status do pedido.

**Modo de operação baseado em aplicativos móveis:** o sistema é acessado por meio de um aplicativo móvel instalado em um dispositivo móvel. os usuários interagem com o sistema por meio da interface do aplicativo. Exemplo: o aplicativo móvel de controle de lanches permite aos usuários fazer pedidos, personalizar itens e rastrear o status da entrega.

**Modo de operação baseado em navegador web:** o sistema é acessado por meio de um navegador web em um dispositivo conectado à internet. Os usuários interagem com o sistema por meio de uma interface web.Exemplo: o sistema de controle de lanches é acessado por meio de um site, onde os usuários podem fazer pedidos, gerenciar suas preferências e acompanhar o status dos pedidos.

### 1.5.2	Requisitos de adaptação ao ambiente (Aspectos legais para aderência a legislação, ambiente de operação crítica como indústria, automação, protocolos de comunicação específicos)
<table border="1">
    <tr>
        <th>Requisito</th>
        <th>Descrição</th>
    </tr>
    <tr>
        <td>Aspectos Legais</td>
        <td>
            Garantir que as práticas da academia estejam em conformidade com a legislação relacionada à saúde, segurança e privacidade dos membros. Certificar-se de que as fichas de treino, consultas nutricionais e sessões psicológicas estejam em conformidade com regulamentações pertinentes.
        </td>
    </tr>
    <tr>
        <td>Ambiente de Operação Crítica</td>
        <td>
            Considerar a academia como um ambiente de operação crítica, onde a saúde e bem-estar dos membros são prioritários. Implementar medidas para garantir a disponibilidade contínua dos serviços de treino, acompanhamento nutricional e sessões psicológicas, minimizando interrupções.
        </td>
    </tr>
    <tr>
        <td>Protocolos de Comunicação Específicos</td>
        <td>
            Adotar protocolos de comunicação específicos para garantir a integração eficiente entre os diferentes serviços oferecidos pela academia. Certificar-se de que a comunicação entre treinadores, nutricionistas, profissionais de saúde mental e membros seja segura e eficaz.
        </td>
    </tr>
</table>


  

## 1.6	Funções do produto (Funções básicas, R1.1 ..., R1.2 … No geral, o que o sistema deve fazer?)
```diff
- Identificam-se aqui as principais funções que o produto desempenhará, descrevendo de forma sintética o objetivo de cada uma.
```
 
No geral, o sistema deve fazer:

**Descritivo:**

- **R1.0 Iniciar Jornada na Academia:**
  - Membro é recebido por um treinador pessoal.

- **R1.1 Avaliação Inicial:**
  - Se (R1.2 Desenvolver Ficha de Treino Personalizada?) então R1.3 Desenvolver Ficha de Treino Personalizada;
  - Senão R1.4 Avaliação Inicial;
  - R1.5 Ficha de Treino Personalizada é desenvolvida, adaptada às metas, condições físicas e preferências do Membro.

- **R1.6 Treino Dinâmico:**
  - Treinos dinâmicos, desafiadores e motivadores são conduzidos.

- **R1.7 Agendar Consulta Nutricional; Discussão de Hábitos Alimentares; Estabelecer Plano Alimentar Personalizado; Integração Treino e Nutrição:**
  - R1.8 Consultas regulares com nutricionista especializado, discussão de hábitos alimentares, estabelecimento de plano alimentar personalizado, integração entre treino e nutrição.

- **R1.9 Agendar Acompanhamento Psicológico; Fornecer Suporte Emocional; Manter Mentalidade Positiva:**
  - R1.10 Oportunidade de agendamento para sessões de acompanhamento psicológico, fornecimento de suporte emocional, estratégias de gerenciamento de estresse e manutenção de mentalidade positiva.

- **R1.11 Oferecer Treinos Flexíveis; Flexibilidade na Escolha de Horários:**
  - R1.12 Variedade de horários para acomodar diversas rotinas pessoais, desde treinos matinais até sessões noturnas.

**Exceções:**

- **R1.13 Membro desiste do treino ou consulta nutricional:**
   - Membro decide não prosseguir com o treino personalizado ou consulta nutricional.

- **R1.14 Membro não consegue agendar consulta nutricional ou discussão de hábitos alimentares:**
   - Membro não consegue agendar consulta nutricional ou discussão de hábitos alimentares.

- **R1.15 Membro não recebe treinos flexíveis ou variedade de modalidades conforme sua rotina pessoal:**
   - Membro não recebe treinos flexíveis ou variedade de modalidades conforme sua rotina pessoal.

- **R1.16 Membro não recebe treinos flexíveis ou variedade de modalidades conforme sua rotina pessoal:**
    - Membro não recebe treinos flexíveis ou variedade de modalidades conforme sua rotina pessoal.

## 1.7	Características dos usuários (identificação da formação dos usuários para suas especialidades no uso do sistema, tal como ensino-médio, graduação, especialista, engenheiro, doutor, etc...)
```diff
- Descrevem-se aqui as principais características dos grupos de usuários esperados para o produto, tais como cargo ou função, permissão de acesso, frequência de uso, nível de instrução, proficiência no processo de negócio e proficiência em informática. 
```

## Principais características dos grupos de usuários esperados:
<table style="border-collapse: collapse; width: 100%; color: #000080;"> <!-- Aplicando Azul Marinho em todo o conteúdo da tabela -->
    <thead style="width: 25%; border: 2px solid black;">
        <th style="width: 25%; border: 2px solid black;">
            Usuários
        </th>
        <th style="width: 25%; border: 2px solid black;">
            Descrição
        </th>
    </thead>
    <tbody style="width: 25%; border: 2px solid black;">
        <tr>
            <td style="width: 25%; border: 2px solid black;">
                Clientes FitWell:
            </td>
            <td style="width: 25%; border: 2px solid black;">
                Membros que participam da academia e utilizam nosso sistema para aprimorar sua experiência. Eles podem visualizar os serviços oferecidos, agendar treinos personalizados, consultar informações nutricionais e manter-se atualizados sobre eventos e atividades especiais. A frequência de uso varia conforme suas preferências e necessidades individuais, com diferentes níveis de instrução sobre o processo de saúde e fitness.
            </td>
        </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
                Instrutores de Treino/Nutricionistas:
            </td>
            <td style="width: 25%; border: 2px solid black;">
                Profissionais especializados responsáveis por criar e conduzir treinos personalizados, oferecer suporte nutricional e acompanhar o progresso dos clientes. Eles utilizam o sistema para agendar consultas, atualizar planos de treino, registrar informações nutricionais e manter comunicação com os membros. Necessitam de conhecimento especializado em suas áreas e habilidades em informática para otimizar suas tarefas diárias.
            </td>
        </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
                Gerentes FitWell:
            </td>
            <td style="width: 25%; border: 2px solid black;">
                Indivíduos responsáveis pela administração da academia, supervisionando operações, gerenciando equipes, ajustando preços e utilizando relatórios para tomar decisões estratégicas. Eles têm acesso completo ao sistema para administrar usuários, visualizar relatórios detalhados e configurar ajustes gerais. O nível de instrução é mais elevado, com proficiência em informática essencial para eficácia na gestão do sistema e suas configurações.
            </td>
        </tr>
    </tbody>
</table>




## 1.8	Restrições (Lei Geral de proteção de dados, etc...)

<h2>Aspectos Técnicos e Gerenciais que Podem Limitar as Opções dos Desenvolvedores:</h2>

<table>
    <thead>
        <tr>
            <th>Nº</th>
            <th>Aspecto</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td><strong>Integração de Sistemas de Informação</strong></td>
            <td>Desenvolver e manter um sistema integrado para gerenciar as fichas de treino personalizadas, informações nutricionais e registros de acompanhamento psicológico pode ser desafiador. A interoperabilidade entre esses sistemas é crucial para fornecer uma visão holística da saúde do membro.</td>
        </tr>
        <tr>
            <td>2</td>
            <td><strong>Privacidade e Segurança de Dados</strong></td>
            <td>Considerando a natureza sensível das informações de saúde, é necessário implementar medidas rigorosas de privacidade e segurança de dados. Cumprir regulamentações como o GDPR pode impor limitações técnicas na coleta, armazenamento e processamento desses dados.</td>
        </tr>
        <tr>
            <td>3</td>
            <td><strong>Desenvolvimento de Plataformas Móveis</strong></td>
            <td>Oferecer aos membros a facilidade de agendar consultas, acessar planos de treino e nutrição através de aplicativos móveis pode ser uma extensão tecnológica necessária. Isso exige habilidades de desenvolvimento de aplicativos e considerações sobre diferentes plataformas móveis.</td>
        </tr>
        <tr>
            <td>4</td>
            <td><strong>Manutenção de Equipamentos de Treino</strong></td>
            <td>A academia deve investir em manutenção preventiva e corretiva dos equipamentos de treino. Falhas técnicas podem interromper as atividades diárias, afetando a experiência do usuário.</td>
        </tr>
        <tr>
            <td>5</td>
            <td><strong>Treinamento e Qualificação de Profissionais</strong></td>
            <td>Garantir que os treinadores, nutricionistas e psicólogos tenham o conhecimento técnico necessário e recebam treinamento contínuo pode ser um desafio gerencial. A qualidade dos serviços depende da competência da equipe.</td>
        </tr>
        <tr>
            <td>6</td>
            <td><strong>Adaptação a Regulações de Saúde e Bem-Estar</strong></td>
            <td>Mudanças nas regulamentações de saúde e bem-estar podem afetar as práticas da academia. Manter-se atualizado e adaptar-se a essas mudanças é vital, envolvendo tanto aspectos técnicos quanto gerenciais.</td>
        </tr>
        <tr>
            <td>7</td>
            <td><strong>Gestão de Horários e Reservas</strong></td>
            <td>Desenvolver um sistema eficiente para a gestão de horários de treinos, consultas nutricionais e sessões psicológicas é crucial para a experiência do usuário. Isso inclui a capacidade de lidar com cancelamentos, remarcações e otimização de recursos.</td>
        </tr>
        <tr>
            <td>8</td>
            <td><strong>Treinamento do Usuário Final</strong></td>
            <td>Fornecer treinamento adequado aos membros para usar efetivamente as plataformas digitais, compreender os planos de treino e nutrição, e agendar consultas online é essencial para garantir a participação ativa e a eficácia dos serviços.</td>
        </tr>
        <tr>
            <td>9</td>
            <td><strong>Gestão Financeira e Sustentabilidade</strong></td>
            <td>Garantir a viabilidade financeira da academia envolve uma gestão cuidadosa dos recursos, investimentos em tecnologia e a capacidade de se adaptar às mudanças nas tendências de fitness e saúde.</td>
        </tr>
        <tr>
            <td>10</td>
            <td><strong>Compliance Legal</strong></td>
            <td>Cumprir com regulamentações legais específicas do setor de saúde e fitness é crucial. Restrições legais podem limitar certas práticas, exigindo conformidade rigorosa para evitar problemas jurídicos.</td>
        </tr>
    </tbody>
</table>

<p>Considerando esses aspectos, é fundamental que a "FitWell" integre soluções técnicas eficazes e adote práticas gerenciais robustas para proporcionar uma experiência holística de saúde aos seus membros, garantindo ao mesmo tempo a conformidade legal e a sustentabilidade do negócio.</p>

## 1.9	Hipóteses de trabalho (Sistema operacional, versão de ferramentas de software, licenças de bibliotecas e de sub-sistemas)
<table border="1">
        <tr>
            <th>Hipótese</th>
            <th>Considerações</th>
        </tr>
        <tr>
            <td>Sistema Operacional</td>
            <td>
                O sistema operacional ideal para suportar as operações da Academia "FitWell" seria aquele que oferece estabilidade e segurança. Recomenda-se a utilização de sistemas operacionais amplamente reconhecidos, como Windows Server ou Linux, garantindo uma base sólida para as aplicações.
            </td>
        </tr>
        <tr>
            <td>Versão de Ferramentas de Software</td>
            <td>
                As ferramentas de software utilizadas devem ser atualizadas para garantir a eficiência e segurança do sistema. Recomenda-se o uso de ferramentas populares e atualizadas para o desenvolvimento, gerenciamento de banco de dados e comunicação entre os diferentes subsistemas.
            </td>
        </tr>
        <tr>
            <td>Licenças de Bibliotecas</td>
            <td>
                Todas as bibliotecas utilizadas no desenvolvimento do sistema devem operar sob licenças que permitam sua integração e distribuição sem violar questões legais. Recomenda-se a verificação cuidadosa das licenças de bibliotecas de terceiros para garantir conformidade.
            </td>
        </tr>
        <tr>
            <td>Licenças de Subsistemas</td>
            <td>
                Os subsistemas, como os aplicativos de agendamento e acompanhamento, devem possuir licenças adequadas para operar dentro do ambiente da academia. Será necessário avaliar as licenças de software para garantir conformidade legal e evitar possíveis problemas futuros.
            </td>
        </tr>
        <tr>
            <td>Integração de Módulos</td>
            <td>
                Para a integração eficiente dos módulos, é necessário garantir a compatibilidade entre as versões de software e bibliotecas utilizadas em cada componente do sistema. Um cuidado especial deve ser dado à integração entre o sistema operacional, aplicativos e subsistemas.
            </td>
        </tr>
        <tr>
            <td>Segurança de Dados</td>
            <td>
                Dada a natureza sensível das informações dos membros, é vital implementar medidas de segurança robustas. O sistema deve adotar práticas de criptografia, controle de acesso e auditoria para proteger a privacidade e integridade dos dados.
            </td>
        </tr>
        <tr>
            <td>Backup e Recuperação</td>
            <td>
                Um sistema eficiente de backup e recuperação deve ser implementado para garantir a disponibilidade contínua dos dados. Isso inclui backups regulares dos dados do cliente, planos de treino, informações nutricionais e registros de acompanhamento psicológico.
            </td>
        </tr>
        <tr>
            <td>Atualizações Contínuas</td>
            <td>
                O sistema deve ser projetado para permitir atualizações contínuas, incorporando feedback dos usuários e adaptando-se às mudanças nas práticas de saúde e fitness. Uma abordagem ágil ao desenvolvimento garantirá a evolução constante do sistema.
            </td>
        </tr>
        <tr>
            <td>Treinamento e Suporte</td>
            <td>
                Será necessário fornecer treinamento adequado para os usuários do sistema, incluindo treinadores pessoais, nutricionistas e profissionais de saúde mental. Um suporte eficaz deve ser estabelecido para lidar com dúvidas e problemas técnicos, garantindo a eficiência operacional.
            </td>
        </tr>
        <tr>
            <td>Monitoramento e Avaliação</td>
            <td>
                Um sistema de monitoramento contínuo deve ser implementado para avaliar o desempenho do sistema, identificar possíveis gargalos e garantir uma experiência contínua e otimizada para os membros da academia.
            </td>
        </tr>
    </table>
        
# 2.  Requisitos específicos

## 2.1 Interfaces externas

### 2.1.1 Visão geral (Tipos de interface, relatórios, gráficos, dashboards)
`- Descreve-se aqui, de forma detalhada, todas as entradas e saídas do produto`

### 2.1.2 Requisitos para interfaces gráficas de usuário (mokups/wireframes)
   

  <table>
        <thead>
            <tr>
                <th colspan="4">
                    REPRESENTAÇÃO DO APLICATIVO
                </th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>
                    <img src="https://github.com/Adersonoliveira/AbexII/blob/main/1.png?raw=true" alt="Imagem 1">
                </td>
                <td>
                    <img src="https://github.com/Adersonoliveira/AbexII/blob/main/formulario.png?raw=true" alt="Imagem 1">
                </td>
                <td>
                    <img src="https://github.com/Adersonoliveira/AbexII/blob/main/2.png?raw=true" alt="Imagem 2">
                </td>
                <tr>
                <td>
                    <img src="https://github.com/Adersonoliveira/AbexII/blob/main/3.png?raw=true" alt="Imagem 3">
                </td>
                <td>
                    <img src="https://github.com/Adersonoliveira/AbexII/blob/main/4.png?raw=true" alt="Imagem 4">
                </td>
             </tr>
            </tr>
        </tbody>
    </table>


## 2.2 Requisitos funcionais

### 2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)
`- Incluir todos os casos de uso que se pretende implementar em uma liberação. Pode-se incluir ainda: um certo caso de uso e seus relacionamentos, todos os casos de uso para um certo ator.`



<table style="border-collapse: collapse; width: 100%; color: #000080;"> <!-- Aplicando Azul Marinho em todo o conteúdo da tabela -->
    <thead style="width: 25%; border: 2px solid black;">
        <th style="width: 25%; border: 2px solid black;">
            Diagrama de Casos de Uso
        </th>
    </thead>
    <tbody style="width: 25%; border: 2px solid black;">
        <tr>
            <td colspan="2" class="bold-title">
              <b>DESCRIÇÃO TEXTUAL DOS CASOS DE USO (Ver: 1.1.1 Descrição Textual.)</b>


Rotina na Academia "FitWell"

Na Academia "FitWell", a busca por uma abordagem holística à saúde é central para cada membro. A rotina diária é cuidadosamente projetada para oferecer não apenas treino físico, mas também suporte nutricional e acompanhamento psicológico personalizado.

1. Treino Personalizado: Maximizando Potenciais Individuais

Desde o início da jornada na academia, cada membro é recebido por um treinador pessoal. Após uma avaliação inicial, é desenvolvida uma ficha de treino personalizada. Esta ficha é adaptada não apenas às metas específicas de fitness, mas também considera condições físicas e preferências individuais. Os treinos são dinâmicos, mantendo-se desafiadores e motivadores.

2. Agendamento de Acompanhamento Nutricional: Nutrição Sob Medida

Os membros têm a facilidade de agendar consultas regulares com um nutricionista especializado na academia. Durante essas sessões, são discutidos hábitos alimentares, metas de saúde e são estabelecidos planos alimentares personalizados. A relação entre treino e nutrição é cuidadosamente integrada, visando otimizar o desempenho físico e promover uma alimentação saudável.

3. Agendamento de Acompanhamento Psicológico: Cuidando da Saúde Mental

Reconhecendo a importância crucial da saúde mental, a "FitWell" oferece a oportunidade de agendamento para sessões de acompanhamento psicológico. Um profissional especializado está disponível para fornecer suporte emocional, estratégias de gerenciamento de estresse e apoio para manter uma mentalidade positiva durante a jornada de saúde e fitness.

4. Treinos Flexíveis e Variedade de Modalidades: Adaptação à Rotina Pessoal

A academia oferece uma variedade de horários para acomodar as diversas rotinas pessoais de seus membros. Desde treinos matinais até sessões noturnas, a flexibilidade é fundamental para garantir que todos possam tirar o máximo proveito da experiência "FitWell".

![](https://github.com/Adersonoliveira/AbexII/blob/main/usecase-diagram(2).jpeg)

  
  </tbody>
</table>



### 2.2.2	Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)

- Expansão de Casos de Uso, Atividades e Contratos:
o	Pré-condições para a realização do caso de uso;
o	Fluxo principal do caso de uso (sucesso), descrito na forma de uma sequência de passos;
o	Fluxos alternativos do caso de uso;
o	Descrições mais formais, como diagramas de estado ou de atividade, se a complexidade do caso de uso exigir;
o	Observações.

### 2.2.2.1 Caso de Uso expandido "solicitação de Treino Personalizado":

 <thead style="width: 25%; border: 2px solid black;">
  <th style="width: 25%; border: 2px solid black;">
    Caso de Uso: solicitação treino Personalizado <br>
    Atores: Cliente <br>Caso de Uso: Treino Personalizado
Atores: Membro
Propósito: Receber treinamento personalizado para maximizar o potencial individual.
Descrição: O Membro inicia sua jornada na academia, sendo recebido por um treinador pessoal. Após uma avaliação inicial, é desenvolvida uma ficha de treino personalizada, adaptada às metas específicas de fitness, condições físicas e preferências individuais. Os treinos são dinâmicos, desafiadores e motivadores.
Tipo: Primário, essencial.
Referência (funções básicas): R1.1, R1.2, R1.3, R1.6, R1.8, R1.10, R1.11, R1.12, R1.13, R1.14, R1.15, R1.16!

Sequências Típicas de Eventos:
 Membro chega à academia.
 Membro é recebido por um treinador pessoal.
 Realização de uma avaliação inicial.
 Desenvolvimento de uma ficha de treino personalizada.
 Treinos dinâmicos são realizados.
    <br> 
    <br>
    Sequências Típicas de Eventos:
 

</th>
  </thead>
 <table border="1">
    <tr>
        <th>Ação do Ator</th>
        <th>Resposta do Sistema</th>
    </tr>
    <tr>
        <td>1 - Iniciar Jornada na Academia</td>
        <td>Membro é recebido por um treinador pessoal.</td>
    </tr>
    <tr>
        <td>2 - Avaliação Inicial;</td>
        <td>Se (Desenvolver Ficha de Treino Personalizada?) então Desenvolver Ficha de Treino Personalizada; Senão Avaliação Inicial;<br>Ficha de Treino Personalizada é desenvolvida, adaptada às metas, condições físicas e preferências do Membro.</td>
    </tr>
    <tr>
        <td>3 - Treino Dinâmico;</td>
        <td>Treinos dinâmicos, desafiadores e motivadores são conduzidos.</td>
    </tr>
    <tr>
        <td>4 - Agendar Consulta Nutricional; Discussão de Hábitos Alimentares; Estabelecer Plano Alimentar Personalizado; Integração Treino e Nutrição;</td>
        <td>Consultas regulares com nutricionista especializado, discussão de hábitos alimentares, estabelecimento de plano alimentar personalizado, integração entre treino e nutrição.</td>
    </tr>
    <tr>
        <td>5 - Agendar Acompanhamento Psicológico; Fornecer Suporte Emocional; Manter Mentalidade Positiva;</td>
        <td>Oportunidade de agendamento para sessões de acompanhamento psicológico, fornecimento de suporte emocional, estratégias de gerenciamento de estresse e manutenção de mentalidade positiva.</td>
    </tr>
    <tr>
        <td>6 - Oferecer Treinos Flexíveis; Flexibilidade na Escolha de Horários;</td>
        <td>Variedade de horários para acomodar diversas rotinas pessoais, desde treinos matinais até sessões noturnas.</td>
    </tr>
    <tr>
        <td>Exceções:</td>
        <td></td>
    </tr>
    <tr>
        <td>7 - Membro desiste do treino ou consulta nutricional.</td>
        <td>Membro decide não prosseguir com o treino personalizado ou consulta nutricional.</td>
    </tr>
    <tr>
        <td>8 - Membro não consegue agendar consulta nutricional ou discussão de hábitos alimentares.</td>
        <td>Membro não consegue agendar consulta nutricional ou discussão de hábitos alimentares.</td>
    </tr>
    <tr>
        <td>9 - Membro não recebe treinos flexíveis ou variedade de modalidades conforme sua rotina pessoal.</td>
        <td>Membro não recebe treinos flexíveis ou variedade de modalidades conforme sua rotina pessoal.</td>
    </tr>
</table>




### 2.2.2.2 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido Solicitar Lanche, Item 2.2.2.1:
<br>

<table style="border-collapse: collapse; width: 100%; color: #000080;"> <!-- Aplicando Azul Marinho em todo o conteúdo da tabela -->
    <thead style="width: 25%; border: 2px solid black;">
        <th style="width: 25%; border: 2px solid black;">
            Diagrama de Atividades - UML
        </th>
    </thead>
    <tbody style="width: 25%; border: 2px solid black;">
        <tr>
            <td style="width: 25%; border: 2px solid black;">
                <img src="https://github.com/Adersonoliveira/AbexII/blob/main/diagra%20abex.png" width="100%" alt="Diagrama de Casos de Uso - FitWell">

# 3	Análise de UCP
```diff
- Com as tabelas de escopo de valor do produto e tempo de desenvolvimento com Use Case Points - UCP. (COCOMO, Planning Poker e APF).Descreve-se aqui uma primeira visão das tecnologias para operacionalização.
```

<!-- Tabela de Escopo de Valor do Produto -->
<h3>Tabela de Escopo de Valor do Produto</h3>
<table border="1">
    <tr>
        <th>Use Case</th>
        <th>Complexidade</th>
        <th>Custo (em Reais)</th>
    </tr>
    <tr>
        <td>Treino Personalizado</td>
        <td>Alta</td>
        <td>R$ 10.000,00</td>
    </tr>
    <tr>
        <td>Acompanhamento Nutricional</td>
        <td>Média</td>
        <td>R$ 7.000,00</td>
    </tr>
    <tr>
        <td>Acompanhamento Psicológico</td>
        <td>Alta</td>
        <td>R$ 12.000,00</td>
    </tr>
    <tr>
        <td>Treinos Flexíveis e Variedade de Modalidades</td>
        <td>Média</td>
        <td>R$ 8.000,00</td>
    </tr>
</table>

<!-- Tabela de Tempo de Desenvolvimento -->
<h3>Tabela de Tempo de Desenvolvimento</h3>
<table border="1">
    <tr>
        <th>Atividade</th>
        <th>Tempo (em semanas)</th>
        <th>Custo (em Reais)</th>
    </tr>
    <tr>
        <td>Desenvolvimento do Treino Personalizado</td>
        <td>4</td>
        <td>R$ 15.000,00</td>
    </tr>
    <tr>
        <td>Implementação do Acompanhamento Nutricional</td>
        <td>3</td>
        <td>R$ 10.000,00</td>
    </tr>
    <tr>
        <td>Integração do Acompanhamento Psicológico</td>
        <td>5</td>
        <td>R$ 18.000,00</td>
    </tr>
    <tr>
        <td>Desenvolvimento de Treinos Flexíveis</td>
        <td>4</td>
        <td>R$ 12.000,00</td>
    </tr>
</table>

<!-- Considerações sobre as Tecnologias -->
<h3>Considerações sobre as Tecnologias</h3>
<table border="1">
    <tr>
        <th>Tecnologia</th>
        <th>Descrição</th>
        <th>Custo Estimado (em Reais)</th>
    </tr>
    <tr>
        <td><strong>Sistema Operacional</strong></td>
        <td>Recomenda-se a utilização de sistemas operacionais estáveis e seguros, como Windows Server ou Linux.</td>
        <td>R$ 5.000,00</td>
    </tr>
    <tr>
        <td><strong>Versão de Ferramentas de Software</strong></td>
        <td>Utilizar ferramentas atualizadas para desenvolvimento, gerenciamento de banco de dados e comunicação entre subsistemas.</td>
        <td>R$ 8.000,00</td>
    </tr>
    <tr>
        <td><strong>Licenças de Bibliotecas</strong></td>
        <td>Todas as bibliotecas devem operar sob licenças compatíveis para garantir conformidade legal.</td>
        <td>R$ 3.000,00</td>
    </tr>
    <tr>
        <td><strong>Licenças de Subsistemas</strong></td>
        <td>Avaliar as licenças dos aplicativos de agendamento e acompanhamento para evitar problemas legais.</td>
        <td>R$ 7.000,00</td>
    </tr>
    <tr>
        <td><strong>Integração de Módulos</strong></td>
        <td>Garantir compatibilidade entre as versões de software e bibliotecas para uma integração eficiente.</td>
        <td>R$ 6.000,00</td>
    </tr>
    <tr>
        <td><strong>Segurança de Dados</strong></td>
        <td>Implementar práticas robustas de criptografia, controle de acesso e auditoria para proteger informações sensíveis dos membros.</td>
        <td>R$ 10.000,00</td>
    </tr>
    <tr>
        <td><strong>Backup e Recuperação</strong></td>
        <td>Estabelecer um sistema eficiente para garantir a disponibilidade contínua dos dados, incluindo informações nutricionais e registros psicológicos.</td>
        <td>R$ 4.000,00</td>
    </tr>
    <tr>
        <td><strong>Atualizações Contínuas</strong></td>
        <td>Projetar o sistema para permitir atualizações contínuas com base no feedback dos usuários e mudanças nas práticas de saúde e fitness.</td>
        <td>R$ 9.000,00</td>
    </tr>
    <tr>
        <td><strong>Treinamento e Suporte</strong></td>
        <td>Fornecer treinamento adequado e suporte eficaz para usuários, incluindo treinadores, nutricionistas e profissionais de saúde mental.</td>
        <td>R$ 6.000,00</td>
    </tr>
    <tr>
        <td><strong>Monitoramento e Avaliação</strong></td>
        <td>Implementar um sistema de monitoramento contínuo para avaliar o desempenho do sistema e garantir uma experiência otimizada para os membros.</td>
        <td>R$ 8.000,00</td>
    </tr>
</table>

<!-- Modos de Operação -->
<h3>Modos de Operação</h3>
<table border="1">
    <tr>
        <th>Modo</th>
        <th>Descrição</th>
        <th>Custo Estimado (em Reais)</th>
    </tr>
    <tr>
        <td><strong>Interface Gráfica de Usuário (GUI)</strong></td>
        <td>O sistema é acessado por meio de uma interface gráfica interativa, como botões, menus e janelas.</td>
        <td>R$ 5.000,00</td>
    </tr>
    <tr>
        <td><strong>Aplicativos Móveis</strong></td>
        <td>Os usuários acessam o sistema por meio de um aplicativo móvel instalado em dispositivos móveis.</td>
        <td>R$ 7.000,00</td>
    </tr>
    <tr>
        <td><strong>Navegador Web</strong></td>
        <td>Acesso ao sistema por meio de um navegador web em dispositivos conectados à internet.</td>
        <td>R$ 6.000,00</td>
    </tr>
</table>

<!-- Valor Total do Custo de Desenvolvimento -->
<h2>Valor Total do Custo de Desenvolvimento: R$ 155.000,00</h2>

