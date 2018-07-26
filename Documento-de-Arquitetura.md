
##  1.  Introdução

Este documento tem como propósito apresentar a arquitetura a ser utilizada no projeto Scalemate, expondo as decisões arquiteturais, em diferentes perspectivas, para que possam ser entendidas e atualizadas. Tem como seu escopo, definir padrões de arquitetura e design,  visualização do projeto em níveis de pacotes e classes, relações entre histórias de usuário, definição de contribuição da arquitetura para requisitos de qualidade. Este documento deve ser mantido e entendido por desenvolvedores e arquitetos envolvidos neste projeto.


### 1.1  Definições, acrônimos e abreviações

MVVM - Model-View-ViewModel
WPF - Windows Presentation Foundation
MVC- Model-View-Controller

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

### 2.1. Versões das tecnologias utilizadas

* Visual Studio 2017
* .NET Framework 4.6.1

## 3. Visões da Arquitetura

### 3.1. Diagrama de Casos de Uso

As principais histórias de usuário do sistema foram extraídas para o diagrama de caso de uso abaixo, que em alto nível de abstração as interações dos usuários com o sistema.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lab-neuro-comp/Scalemate/img/use-case-diagram.png" width="400">
</p>


### 3.2. Visão Lógica

Nesta seção é apresentada de forma sucinta a lógica do sistema e suas principais relações dentro de pacotes e classes.

#### 3.2.1. Diagrama de Pacotes

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lab-neuro-comp/Scalemate/img/package-diagram.png" width="400">
</p>
* Models: Nas classes modelo ficam armazenadas as regras de negócio e classes de domínio da aplicação;
* Views: Neste pacote ficam armazenadas as views, implementadas em arquivos .xaml e as ViewModels que ficam responsáveis por manter a comunicação entre as Models e as Views
* Resources: Neste pacote ficam arquivos de imagem e arquivos de localizações (.resx)
* Data: Neste pacote fica a interface entre a persistência de dados e as classes modelo da aplicação.

#### 3.2.2. Diagrama de Classes (subdividir de acordo com os pacotes)

## 3.3. Visão de Implementação

##### 3.3.1. Visão Geral

Explicar o WPF e sua implementação padrão seguindo o MVVM
O MVVM é um padrão de arquitetura baseado em MVC
[[img/mvvm-diagram.png]]
[This subsection names and defines the various layers and their contents, the rules that govern the inclusion to a given layer, and the boundaries between layers. Include a component diagram that shows the relations between layers. ]

##### 3.3.2. Camadas

[For each layer, include a subsection with its name, an enumeration of the subsystems located in the layer, and a component diagram.]


## 3.4. Visão de Dados

Os dados serão persistidos por meio de arquivos locais, que serão armazenados em um sistema de pastas dentro do local onde a aplicação estiver executando. Os arquivos, serão de formato json e csv. A hierarquia das pastas será representada da seguinte forma:

* assets
  * scales
  * results

## 4. Qualidade

Ficaram evidenciadas várias características da arquitetura. Entre elas, é importante destacar aquelas que reforçam requisitos de qualidades necessários para a entrega do produto.
Utilizando o MVVM, o sistema será extensível, e poderá ser utilizado como uma unidade dentro de outros sistemas (TestPlatform). Poderá ser também mais confiável e facilmente portável para qualquer computador com Windows 7 ou superior.