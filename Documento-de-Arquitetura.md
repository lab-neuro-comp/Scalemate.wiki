
##  1.  Introdução

Este documento tem como propósito apresentar a arquitetura a ser utilizada no projeto Scalemate, expondo as decisões arquiteturais, em diferentes perspectivas, para que possam ser entendidas e atualizadas. Tem como seu escopo, definir padrões de arquitetura e design,  visualização do projeto em níveis de pacotes e classes, relações entre histórias de usuário, definição de contribuição da arquitetura para requisitos de qualidade. Este documento deve ser mantido e entendido por desenvolvedores e arquitetos envolvidos neste projeto.


### 1.1  Definições, acrônimos e abreviações

* MVVM - Model-View-ViewModel
* WPF - Windows Presentation Foundation
* MVC- Model-View-Controller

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
* [MaterialDesignInXAML](https://github.com/MaterialDesignInXAML/MaterialDesignInXamlToolkit)
* [MahApps.Metro](https://github.com/MahApps/MahApps.Metro)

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

* **Models**: Nas classes modelo ficam armazenadas as regras de negócio e classes de domínio da aplicação;
* **Views**: Neste pacote ficam armazenadas as views, implementadas em arquivos .xaml e as ViewModels que ficam responsáveis por manter a comunicação entre as Models e as Views
* **Resources**: Neste pacote ficam arquivos de imagem e arquivos de localizações (.resx)
* **Data**: Neste pacote fica a interface entre a persistência de dados e as classes modelo da aplicação.

#### 3.2.2. Diagrama de Classes (subdividir de acordo com os pacotes)

##### 3.2.2.1 Diagrama de Classes das Models

[[img/model-diagram.png]]

## 3.3. Visão de Implementação

##### 3.3.1. Visão Geral (WINFORMS)

A aplicação utiliza como base o WPF, um subsistema gráfico da Microsoft para criação de interfaces gráficas que pode ser utilizado para desenvolvimento Desktop. Entre a comunidade de desenvolvimento desta plataforma, é tida como padrão arquitetural principal o MVVM, que foi lançado pela Microsoft em conjunto com o WPF, que é baseado no também padrão MVC, onde existem camadas bem definidas com papéis a seguir. O diagrama abaixo simplifica as camadas que são utilizadas dentro deste tipo de aplicação.

[[img/mvvm-diagram.png]]
* Data: Converte dados em arquivos json e csv e os persiste nos arquivos
* Model:  Representa a camada de classes de domínio
* ViewModel: responsável por fazer uma conversão da model para que seja mais facilmente apresentada e gerenciada. Esta camada gerencia comandos e não está relacionada a uma view especifica mas sim um dado em que esteja ligado (data binding) permitindo a atualização do seu estado instantânea.
* View: É aquilo que apresentado, a interface de usuário.

## 3.4. Visão de Dados

Os dados serão persistidos por meio de arquivos locais, que serão armazenados em um sistema de pastas dentro do local onde a aplicação estiver executando. Os arquivos, serão de formato json e csv. A hierarquia das pastas será representada da seguinte forma:

* assets
  * scales
  * results

## 4. Qualidade

Ficaram evidenciadas várias características da arquitetura. Entre elas, é importante destacar aquelas que reforçam requisitos de qualidades necessários para a entrega do produto.
Utilizando o MVVM, o sistema será extensível, e poderá ser utilizado como uma unidade dentro de outros sistemas (TestPlatform). Poderá ser também mais confiável e facilmente portável para qualquer computador com Windows 7 ou superior.