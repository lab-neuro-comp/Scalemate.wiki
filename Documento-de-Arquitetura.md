##  1.  Introdução

Este documento tem como propósito apresentar a arquitetura a ser utilizada no projeto Scalemate, expondo as decisões arquiteturais, em diferentes perspectivas, para que possam ser entendidas e atualizadas. Tem como seu escopo, definir padrões de arquitetura e design,  visualização do projeto em níveis de pacotes e classes, relações entre histórias de usuário, definição de contribuição da arquitetura para requisitos de qualidade. Este documento deve ser mantido e entendido por desenvolvedores e arquitetos envolvidos neste projeto.


### 1.1  Definições, acrônimos e abreviações

MVVM - Model-View-ViewModel

### Visão geral (deve ser completada depois da finalização do documento)

## 2. Objetivos arquiteturais e Restrições

 - Estruturação do time passagem de conhecimento, pequeno
 - Portabilidade
 - Distribuilção
 - Reuso (Testplatform)
 - Uso do visual studio
 - Desktop
 - Prazos
 - Código legado (antigo scalemate)
 - MANUTENIBILIDADE 
 - Utilização de arquitetura 

## 3. Visões da Arquitetura

### 3.1. Descrição das Histórias de Usuário

[[img/use-case-diagram.png]]


### Visão Lógica
*[This section describes the architecturally significant parts of the design model, such as its decomposition into subsystems and packages. And for each significant package, its decomposition into classes and class utilities. You should introduce architecturally significant classes and describe their responsibilities, as well as a few very important relationships, operations, and attributes.]*

#### Diagrama de Pacotes

#### Diagrama de Classes (subdividir de acordo com os pacotes)

### Visão de Processo
#### Diagrama de sequência

*[This section describes the system's decomposition into lightweight processes (single threads of control) and heavyweight processes (groupings of lightweight processes). Organize the section by groups of processes that communicate or interact. Describe the main modes of communication between processes, such as message passing, interrupts, and rendezvous.]*


## Visão de Implementação

##### Visão Geral

Explicar o WPF e sua implementação padrão seguindo o MVVM
[[img/mvvm-diagram.png]]
[This subsection names and defines the various layers and their contents, the rules that govern the inclusion to a given layer, and the boundaries between layers. Include a component diagram that shows the relations between layers. ]

##### Camadas

[For each layer, include a subsection with its name, an enumeration of the subsystems located in the layer, and a component diagram.]


## Visão de Dados

[Como eles vão ser persistidos, etc]

## Qualidade

[A description of how the software architecture contributes to all capabilities (other than functionality) of the system: extensibility, reliability, portability, and so on. If these characteristics have special significance, for example safety, security or privacy implications, they should be clearly delineated.]