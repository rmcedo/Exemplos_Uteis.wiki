# Manual Dev ERP

[SeniorX Front-End Generator](#seniorx-front-end-generator-)

[Utilizando o SeniorX na IDE Eclipse](#utilizando-o-seniorx-na-ide-eclipse)

[Acesso ao Portainer](#acesso-ao-portainer)

[Gerando um JavaDoc](#gerando-um-javadoc)

[Instalando e Configurando o SonarLint ao Eclipse](#instalando-e-configurando-o-sonarlint-ao-eclipse)

[Binding dos Projetos do Eclipse no plugin SonarLint](#binding-dos-projetos-do-eclipse-no-plugin-sonarlint)

## SeniorX Front-End Generator

Para iniciarmos a geração automática do Front-End a partid do Projeto Back-End do SeniorX, precisamos do arquivo 'my_domain_my_service.ed.json'

*  Encontraremos ela no caminho 'C:\Git\go-dev-2023-seniorx\projeto-individual\projeto-individual\java\server\src-gen\main\resources'

<div align="center">
<img src="/assets/Hierarquia do Projeto.png">
</div>


*  Em seguida, devemos criar uma pasta onde teremos nosso projeto do Front-End, separado do Back-End

<div align="center">
<img src="/assets/CMDnaURL.gif">
</div>

* No terminal, digite o comando `fg all` e selecione o arquivo que copiamos do Back-End 'my_domain_my_service.ed.json'

<div align="center">
<img src="/assets/fgAll.gif">
</div>

1. Após a geração das fontes, abra com sua IDE favorita. Indico a utilização do VSCode, IDE mais utilizada para projeto Front-End

2. Utilizando o VSCode, abrimos o projeto gerado. Abrindo o terminal no VSCode, executamos o comando `npm i`  para a instalação dos módulos necessários

3. Após a finalização da instalação, executamos o comando `npm start` para iniciarmos o nosso projeto

## Utilizando o SeniorX na IDE Eclipse

Baixe a versão mais atual do Eclipse pelo seguinte link: [Clique aqui para acessar](https://eclipseide.org/)

* No wizard de instalação, procure a versão do Eclipse para Java EE e Web Developers

> Para podermos trabalhar com o SeniorX, será necessário instalar os seguintes plugins:

>> 1. SDL [33.3.9]( http://platform.plugins.senior.com.br/updatesite/sdl/releases/33.3.9/ )
>> 2. EDL [31.2.3]( http://platform.plugins.senior.com.br/updatesite/edl/releases/31.2.3/)
>> 3. PDL [2.4.1]( http://platform.plugins.senior.com.br/updatesite/pdl/releases/2.4.1/ )

* No Eclipse, em Help -> Install New Software; Instale os 3 plugins acima

<div align="center">
<img src="/assets/Instalação Plugins SeniorX no Eclipse.gif">
</div>

* Para importar um projeto SeniorX, devemos ir em 'File -> Import -> Maven -> Existing Maven Projects' e selecionar o projeto desejado na pasta onde você clonou o repositório

* Em seguida, ao importa e buildar o projeto selecionado, vá em Package Explorer, selecione com o botão direito a pasta do projeto importado e repita a importação passada anteriormente, mas na pasta 'Java'.
    * Selecione os arquivosPOM que apareceram e finalize a importação. Espero o Build do projeto.

1. Após as importações, procure  o server do seu projeto dentro do IMPL
2. Selecione  com o botão direito do mouse e vá até 'Run As'
3. Abra a opção 'Run Configurations'
4. Na aba 'Arguments' copie e cole os seguintes comandos, substituindo pelos seus dados:
<div align="center">

       -Dspring.profiles.active=dev
       -Dservicemodel.logger.br.com.senior.messaging.security=DEBUG
       -Ddb.url=jdbc:postgresql://localhost:5432/NOME-DB
       -Ddb.username=USERNAME DB
       -Ddb.password= SENHA DB
       -Ddb.migration.ondemand=true

</div>
5. Na aba 'Environment', cole os seguintes dados, substituindo pelos seus dados:
<div align="center">

        BROKER_HOST=teste446.interno.senior.com.br
        BROKER_PASS=admin
        BROKER_PORT=5674
        BROKER_USER=admin
        TENANT=SEUTENTANT
        VIRTUAL_HOST=SEUVIRTUALHOST
        
</div>

<div align="center">
<img src="/assets/Run As.gif">
</div>

## Acesso ao Portainer


* Para acessar o portainer local, acesse o link:
[Portainer Local](http://10.248.193.20:9000/#!/auth)

Utilize as seguintes credenciais:

    USER: admin     PASSWORD: portainer

<div align="center">
<img src="/assets/acessoPortainerLocal.gif">
</div>


* Para acessar o portainer geral, acesso o link:
[Portainer Geral](http://teste217:9000/#!/auth)

Utilize as seguintes credenciais:

    USER: admin     PASSWORD: Senior@2023!

<div align="center">
<img src="/assets/acessoPortainerGeral.gif">
</div>

## Gerando um JavaDoc

* Para documentar um projeto, seguimos o padrão:


        /**
        * TEXTO DE EXEMPLO
        *
        *
        * @author
        */

* No Eclipse, vá em 'Project -> generate javadoc' e selecione os packages que deseja documentar

## Instalando e Configurando o SonarLint ao Eclipse

* Acesso o link: [Sonar for Eclipse IDE](https://www.sonarsource.com/products/sonarlint/features/eclipse/), ao clica-lo você será redirecionado para o marketplace do ECLIPSE

<div align="center">
<img src="/assets/Sonar01.jpg">
</div>


* No Eclipse, vá em HELP e selecione a opção Eclipse Marketplace

<div align="center">
<img src="/assets/Sonar02.jpg">
</div>

* No site do Marketplace, arraste a opção Install do SonarLint para a janela do Markplace aberta do Eclipse e siga as instruções da IDE para finalizar a instalação

<div align="center">
<img src="/assets/Sonar03.jpg">
</div>

* Após a finalização da Instalação, realize a sua configuração utilizando o seguinte passo-a-passo: [Configuração](https://github.com/SonarSource/sonarlint-eclipse/wiki/Connected-Mode)
* Vá em File -> New -> Other

<div align="center">
<img src="/assets/Sonar04.jpg">
</div>

* Procure a pasta do SonarLint e clique em New SonarQube/SonarCloud Connection

<div align="center">
<img src="/assets/Sonar05.jpg">
</div>

* Para realizar a conexão com o SonarQube da Senior, realize os seguintes passos:

<div align="center">
<img src="/assets/Sonar06.jpg">
</div>

* Quando for solicitado o URL do servido do SonarQube, utilize o seguinte URL: <https://sonar.senior.com.br/> e em seguida clique em next

<div align="center">
<img src="/assets/Sonar07.jpg">
</div>

* Para validar sua conexão com o servido da Senior no SonarQube, selecione a opção Token:

<div align="center">
<img src="/assets/Sonar08.jpg">
</div>

* Em <https://sonar.senior.com.br>, vá até seu painel do usário e entre em My Account -> security
<div align="center">
<img src="/assets/Sonar09.jpg">

</div>

* Na aba Security, dê um nome para seu novo Toke e em seguida clique em Generate

<div align="center">
<img src="/assets/Sonar10.jpg">
</div>

* Copie o token gerado e adicione no inpiut Toker do Eclipse, em seguida, clique em Finish

<div align="center">
<img src="/assets/Sonar11.jpg">
</div>

## Binding dos Projetos do Eclipse no plugin SonarLint

* Após a configuração inicial, será necessário vincular seu projeto em desenvolvimento com o plugin do SonarLint. Para isso siga os seguintes passos:

* Na View do SonarLint, clique com o botão direito sobre a conexão com o SonarQube da Senior e selecione a opção Bind Projects

<div align="center">
<img src="/assets/Sonar12.jpg">
</div>

* No Wizarda aberto, selecione a opção Add

<div align="center">
<img src="/assets/Sonar13.jpg">
</div>

* Selecione o projeto que necessita importar e clique em OK

<div align="center">
<img src="/assets/Sonar14.jpg">
</div>

* Siga com Next e em seguida Finish. Pronto, seu pluing está configurado

<div align="center">
<img src="/assets/Sonar15.jpg">
</div>