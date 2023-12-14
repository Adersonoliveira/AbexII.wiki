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
Referência (funções básicas): R1.1, R1.2, R1.3, R1.6, R1.8, R1.10, R1.11, R1.12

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
  <table style="border-collapse: collapse; width: 100%; color: #000080;"> <!-- Aplicando Azul Marinho em todo o conteúdo da tabela -->
      <thead style="width: 25%; border: 2px solid black;">
          <th style="width: 25%; border: 2px solid black;">
              Ação do Ator
          </th>
          <th style="width: 25%; border: 2px solid black;">
              Resposta do Sistema
          </th>
      </thead>
      <tbody style="width: 25%; border: 2px solid black;">
          <tr>
              <td style="width: 25%; border: 2px solid black;">
                  1 - Iniciar Jornada na Academia
              </td>
              <td style="width: 25%; border: 2px solid black;">
                  Membro é recebido por um treinador pessoal.
              </td>
          </tr>
          <tr>
            <td style="width: 25%; border: 2px solid black;">
              2 - Avaliação Inicial;
                if (Desenvolver Ficha de Treino Personalizada?) then (sim)
                  Desenvolver Ficha de Treino Personalizada;
                else (não)
                  Avaliação Inicial;
                endif
            </td>
            <td style="width: 25%; border: 2px solid black;">
              Ficha de Treino Personalizada é desenvolvida, adaptada às metas, condições físicas e preferências do Membro.
            </td>
         </tr>
         <tr>
            <td style="width: 25%; border: 2px solid black;">
              3 - Treino Dinâmico;
            </td>
            <td style="width: 25%; border: 2px solid black;">
              Treinos dinâmicos, desafiadores e motivadores são conduzidos.
            </td>
        </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
              4 - Agendar Consulta Nutricional;
                Discussão de Hábitos Alimentares;
                Estabelecer Plano Alimentar Personalizado;
                Integração Treino e Nutrição;
            </td>
            <td style="width: 25%; border: 2px solid black;">
              Consultas regulares com nutricionista especializado, discussão de hábitos alimentares, estabelecimento de plano alimentar personalizado, integração entre treino e nutrição.
            </td>
        </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
              5 - Agendar Acompanhamento Psicológico;
                Fornecer Suporte Emocional;
                Manter Mentalidade Positiva;
            </td>
            <td colspan="1" style="width: 25%; border: 2px solid black;">
              Oportunidade de agendamento para sessões de acompanhamento psicológico, fornecimento de suporte emocional, estratégias de gerenciamento de estresse e manutenção de mentalidade positiva.
            </td>
        </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
              6 - Oferecer Treinos Flexíveis;
                Flexibilidade na Escolha de Horários;
            </td>
            <td style="width: 25%; border: 2px solid black;">
              Variedade de horários para acomodar diversas rotinas pessoais, desde treinos matinais até sessões noturnas.
            </td>
        </tr>
        <tr>
            <td colspan="2" class="bold-title">
              Exceções:
            </td>
        </tr>
        <tr>
              <td style="width: 25%; border: 2px solid black;">
                  7 - Membro desiste do treino ou consulta nutricional.
              </td>
              <td style="width: 25%; border: 2px solid black;">
                  Membro decide não prosseguir com o treino personalizado ou consulta nutricional.
              </td>
          </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
              8 - Membro não consegue agendar consulta nutricional ou discussão de hábitos alimentares.
            </td>
            <td style="width: 25%; border: 2px solid black;">
              Membro não consegue agendar consulta nutricional ou discussão de hábitos alimentares.
            </td>
        </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
              9 - Membro não recebe treinos flexíveis ou variedade de modalidades conforme sua rotina pessoal.
            </td>
            <td style="width: 25%; border: 2px solid black;">
              Membro não recebe treinos flexíveis ou variedade de modalidades conforme sua rotina pessoal.
            </td>
        </tr>
      </tbody>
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
                <img src="https://raw.githubusercontent.com/Adersonoliveira/AbexII/main/abexII.diagrama.png" width="100%" alt="Diagrama de Casos de Uso - FitWell">

           

