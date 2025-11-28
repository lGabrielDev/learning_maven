<h1 align="center">
    <span>Maven</span>
    <img src="./img/maven.png" width="100px" align="center">
</h1>


<br>
<br>

## Bibliotecas / libraries 

### O que são?

Uma biblioteca é um conjunto de códigos, classes e funções que outra pessoa ou equipe já escreveu, testou e disponibilizou para resolver problemas comuns. Elas são como "caixas de ferramentas" prontas para uso.

<br>

### Por que usar?

A ideia central é a reutilização de código.
Imagine que você precisa fazer algo complexo, como manipular datas e horários ou fazer uma requisição na internet. Você poderia escrever centenas de linhas de código do zero para fazer isso, mas por quê?
Se já existe uma solução pronta e confiável para resolver esse problema, você não precisa "reinventar a roda". Você simplesmente pega a ferramenta pronta (a biblioteca), conecta ao seu projeto e usa a funcionalidade imediatamente.

Em resumo: Usamos bibliotecas para economizar tempo, evitar erros e focar na lógica específica do nosso próprio projeto, em vez de perder tempo construindo funcionalidades básicas que já existem.


📖 No contexto do Java, essas bibliotecas são geralmente distribuídas em arquivos compactados chamados . `jar` . 


<br>
<br>

## Como utilizar bibliotecas / libraries no seu projeto? 

Para que o seu código Java consiga usar as classes dentro de um arquivo `.jar` que você baixou, o ambiente de execução (JVM) e a sua IDE precisam saber onde esse arquivo está.

Basicamente, precisamos baixar essa biblioteca na internet e configurar o caminho (classpath) no nosso projeto. Geralmente usamos uma pastinha 'lib'.



1. Criamos um projeto java (vsCode / Intellij)

2. Baixamos a biblioteca `.jar` e colocamos em uma pasta no projeto, geralmente chamada **'lib'**

3. Configure o Classpath: Você precisa adicionar o arquivo ou a pasta nas configurações de "Library" da sua IDE.

    <br>
   
    - No Intellij:

    <img src="./img/lib_example_intellij.png" width="500px">

    <br>
    <br>
   
    - No VsCode:

    ![intellij example image](./img/lib_example_vs_code.png)



<br>
<br>

💡 Legal lembrar que o JDK ja vem com algums libs/bibliotecas já instaladas....

- **java.lang** -->  (classes fundamentais como String e Math)
- **java.util** -->  (utilitários como ArrayList e Date)
- **java.io** -->  (leitura/escrita de arquivos)
- **java.time** -->  (datas e horas modernas)
- etc...

<hr>
<br>





## O que é o Maven? 

O problema de usar bibliotecas da maneira acima, é que é chato ter que procurar, baixar e configurar o classpath toda vez que precisar de uma nova biblioteca.  É aí que o maven aparece.

A ideia central do Maven é: Em vez de gerenciar arquivos .jar manualmente, você apenas declara quais bibliotecas seu projeto precisa em um arquivo de configuração centralizado chamado pom.xml.


- Ele baixa automaticamente o **.jar** da internet.
- Ele resolve dependências transitivas (se a sua lib A precisa da B e da C, ele baixa B e C automaticamente).
- Ele configura o classpath da sua IDE para você.


<br>
<br>

### Como utilizar bibliotecas utilizando Maven?
Aqui, chamamos essas libs/bibliotecas de **'dependencies'**. Vamos gerenciar essas dependencias utilizando o arquivo `pom.xml`.



1. Escolhemos a dependencie/biblioteca que queremos usar aqui no [maven repository](https://mvnrepository.com/).

2. Você edita o pom.xml e adiciona a seção `<dependencies>`

3. Você especifica qual biblioteca quer usando três identificadores: **groupId**, **artifactId** e **version**.

    ```xml
        <project>
        <!-- ... outras configurações do projeto ... -->

        <dependencies>
            <!-- Início da declaração da dependência GSON -->
            <dependency>
                <groupId>com.google.code.gson</groupId>
                <artifactId>gson</artifactId>
                <version>2.10.1</version>
            </dependency>
            <!-- Fim da declaração -->
        </dependencies>
    </project>
    ```

    4. Sua IDE (ou o comando ` mvn install` ) detecta a mudança e:

        - Baixa o `.jar` (biblioteca) do repositório central da internet

        - Salva o arquivo no seu repositório local (~/.m2/repository/ na sua máquina)

        - Configura automaticamente o classpath do seu projeto

<br>
<br>

## 🌟 O Principal Motivo de Usar Maven
Gerenciamento de dependências automatizado. Você nunca mais precisa se preocupar em mexer com arquivos .jar manualmente ou resolver erros de classpath na sua IDE.


