
##  1.  Introdução

Este documento tem como propósito apresentar a arquitetura a ser utilizada no projeto Scalemate, expondo as decisões arquiteturais, em diferentes perspectivas, para que possam ser entendidas e atualizadas. Tem como seu escopo, definir padrões de arquitetura e design,  visualização do projeto em níveis de pacotes e classes, relações entre histórias de usuário, definição de contribuição da arquitetura para requisitos de qualidade. Este documento deve ser mantido e entendido por desenvolvedores e arquitetos envolvidos neste projeto.


### 1.1  Definições, acrônimos e abreviações

MVVM - Model-View-ViewModel

## 2. Objetivos arquiteturais e Restrições

Devem ser observados requisitos, objetivos de negócio e restrições de contexto para decisões arquiteturais. Dessa forma, estão descritos abaixo fatores que influem na arquitetura.
 - Necessidade de portabilidade do sistema, fácil instalação acesso e distribuição;
 - Possibilidade de reuso em sistemas maiores do laboratório, como o TestPlatform;
 - Restrição de uso de ambiente de desenvolvimento Visual Studio 2017
 - Aplicação de sistemas desktop
 - Facilitação de implementações por meio da utilização da arquitetura.
 - Aproveitamento do código originalmente utilizado neste projeto.
 - Aumentar a facilidade de manutenibilidade de código
 - Utilização de arquitetura bem definida e orientada para o time como um todo

## 3. Visões da Arquitetura

### 3.1. Diagrama de Casos de Uso

As principais histórias de usuário do sistema foram extraídas para o diagrama de caso de uso abaixo, que em alto nível de abstração as interações dos usuários com o sistema.

[[img/use-case-diagram.png]]


### 3.2. Visão Lógica
*[This section describes the architecturally significant parts of the design model, such as its decomposition into subsystems and packages. And for each significant package, its decomposition into classes and class utilities. You should introduce architecturally significant classes and describe their responsibilities, as well as a few very important relationships, operations, and attributes.]*

#### 3.2.1. Diagrama de Pacotes

#### 3.2.2. Diagrama de Classes (subdividir de acordo com os pacotes)

### 3.3. Visão de Processo
#### 3.3.1. Diagrama de sequência

*[This section describes the system's decomposition into lightweight processes (single threads of control) and heavyweight processes (groupings of lightweight processes). Organize the section by groups of processes that communicate or interact. Describe the main modes of communication between processes, such as message passing, interrupts, and rendezvous.]*


## 3.4. Visão de Implementação

##### 3.4.1. Visão Geral

Explicar o WPF e sua implementação padrão seguindo o MVVM
[[img/mvvm-diagram.png]]
[This subsection names and defines the various layers and their contents, the rules that govern the inclusion to a given layer, and the boundaries between layers. Include a component diagram that shows the relations between layers. ]

##### 3.4.2. Camadas

[For each layer, include a subsection with its name, an enumeration of the subsystems located in the layer, and a component diagram.]


## 3.5. Visão de Dados

[Como eles vão ser persistidos, etc]

## 4. Qualidade

[A description of how the software architecture contributes to all capabilities (other than functionality) of the system: extensibility, reliability, portability, and so on. If these characteristics have special significance, for example safety, security or privacy implications, they should be clearly delineated.]