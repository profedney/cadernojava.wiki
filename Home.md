# Caderno Java e Kotlin



## **Criando seu primeiro programa em Java - Olá, Mundo!**

### **Introdução**
Neste tutorial, você aprenderá como criar e executar um simples programa "Olá, Mundo!" em Java. Utilizaremos o [W3Schools](https://www.w3schools.com/java/java_intro.asp) para a documentação de referência e o [Replit](https://replit.com/~) para executar o código.

### **Passo 1: Configurando o ambiente no Replit**

1. **Acesse o Replit:**
   - Visite o site [Replit](https://replit.com/) e crie uma conta, caso ainda não tenha.
   - Após o login, clique em **"Create"** para criar um novo projeto.

2. **Escolha Java como a linguagem:**
   - Na lista de linguagens, selecione **Java**.

3. **Nomeie seu projeto:**
   - Dê um nome ao seu projeto, como "OlaMundoJava".

4. **Crie o projeto:**
   - Clique em **"Create Repl"** para criar o projeto.

### **Passo 2: Escrevendo o código**

1. **Entendendo a estrutura básica:**
   - No arquivo `Main.java`, você verá uma estrutura básica de um programa Java.
   - O W3Schools explica a estrutura de um programa Java [aqui](https://www.w3schools.com/java/java_syntax.asp).

2. **Escreva o código "Olá, Mundo":**
   - Substitua o conteúdo de `Main.java` pelo seguinte código:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Olá, Mundo!");
    }
}
```

3. **Explicação do código:**
   - `public class Main`: Define uma classe chamada `Main`. Em Java, todo código deve estar dentro de uma classe.
   - `public static void main(String[] args)`: Este é o método principal que o Java executa ao rodar o programa.
   - `System.out.println("Olá, Mundo!");`: Imprime o texto "Olá, Mundo!" na tela.

### **Passo 3: Executando o código**

1. **Execute o programa:**
   - No Replit, clique no botão **"Run"** para executar o código.
   - O resultado "Olá, Mundo!" aparecerá na console à direita.

### **Passo 4: Consultando a documentação do W3Schools**

1. **Aprenda mais sobre Java:**
   - Para entender mais sobre os conceitos básicos de Java, como variáveis, loops, e métodos, consulte a documentação do W3Schools [aqui](https://www.w3schools.com/java/).

### **Conclusão**
Parabéns! Você criou e executou seu primeiro programa em Java. Este é o ponto de partida para aprender mais sobre a linguagem e começar a desenvolver programas mais complexos.



# 1- Java - Olá Mundo
Para programar e compilar um programa em Java no Windows 10 usando a IDE DrJava, você precisa seguir algumas etapas. Certifique-se de verificar se você possui as ferramentas Java Runtime Environment (JRE) e Java Development Kit (JDK) instaladas em seu sistema antes de começar.

Verificando se o JRE e o JDK estão instalados:

Abra o "Prompt de Comando" (CMD) ou o "Windows PowerShell" e digite os seguintes comandos para verificar a instalação do JRE e do JDK:

Verifique a versão do JRE:

`java -version`

Isso deve exibir informações sobre a versão do JRE, caso esteja instalado.

Verifique a versão do JDK:

`javac -version`

Isso deve exibir informações sobre a versão do JDK, caso esteja instalado.

Se nenhum dos comandos retornar uma versão, você precisará instalar o JDK.

Instalando o JDK (caso não esteja instalado):

Baixe o JDK mais recente da Oracle ou de outra fonte confiável. Certifique-se de escolher a versão adequada ao seu sistema operacional (Windows 64 bits ou 32 bits).

Execute o instalador do JDK e siga as instruções na tela para concluir a instalação.

Configurando as variáveis de ambiente:

Após a instalação do JDK, você precisará configurar as variáveis de ambiente para que o sistema saiba onde encontrar o JDK. Para fazer isso:

a. Pressione a tecla Windows, digite "Variáveis de ambiente" e selecione "Editar variáveis de ambiente do sistema".

b. Na janela "Propriedades do sistema", clique no botão "Variáveis de ambiente".

c. Na seção "Variáveis de sistema", encontre a variável "Path" e clique em "Editar".

d. Adicione o caminho para a pasta "bin" do JDK ao final da lista. Por exemplo, se o JDK estiver instalado em "C:\Program Files\Java\jdk1.8.0_301\bin", adicione este caminho ao final da lista.

Clique em "OK" para fechar todas as janelas de configuração de variáveis de ambiente.

Programando e compilando um programa "Olá Mundo" com DrJava:

Baixe e instale a IDE DrJava a partir do site oficial: http://www.drjava.org/

Abra o DrJava.

No DrJava, clique em "File" (Arquivo) e escolha "New" (Novo) para criar um novo arquivo de código.

Digite o seguinte código Java no novo arquivo:


     public class Ola {
       public static void main(String[] args) {
         System.out.println("Olá Mundo");
       }
     }

Salve o arquivo com o nome "Ola.java" em um local de sua escolha.

Clique em "Compile" (Compilar) no DrJava para compilar o programa. Certifique-se de que não haja erros de compilação.

Após a compilação bem-sucedida, clique em "Run" (Executar) para executar o programa. Você verá a saída "Olá, Mundo!" no console.

# 2- Variaveis java

https://github.com/profedney/cadernojava/blob/main/Main.java



# 3 - Kotlin: Olá Mundo e Uso de Variáveis

https://github.com/profedney/cadernojava/blob/main/main.kt

Neste tutorial, vamos aprender a escrever um programa simples em Kotlin que exibe "Olá Mundo" e como declarar e utilizar variáveis. Vamos usar a [documentação do W3Schools](https://www.w3schools.com/kotlin/) como referência e o [Replit](https://replit.com/) para rodar nosso código.

## Requisitos

- Conta no [Replit](https://replit.com/)
- Acesso à internet
- Conhecimentos básicos de programação (desejável)

## Passo 1: Criando o Projeto no Replit

1. Acesse [Replit](https://replit.com/).
2. Faça login ou crie uma conta.
3. Na página inicial, clique em **Create**.
4. Escolha **Kotlin** como linguagem de programação.
5. Dê um nome ao seu projeto, como `OlaMundoKotlin`.
6. Clique em **Create Repl**.

## Passo 2: Escrevendo o Programa

No arquivo `Main.kt`, substitua o conteúdo com o seguinte código:

```kotlin
fun main() {
  println("Olá Mundo")   // Exibe a mensagem Olá Mundo

  // Declaração de variáveis
  var nome: String = "Edney"
  val nascimento: Int = 1975

  // Exibe o nome e o ano de nascimento
  println(nome)
  println(nascimento)

  // Outros exemplos de tipos de variáveis
  val myNum: Int = 5                // Número inteiro
  val myDoubleNum: Double = 5.99     // Número com ponto flutuante (Double)
  val myLetter: Char = 'D'           // Caractere (Char)
  val myBoolean: Boolean = true      // Booleano (Verdadeiro ou Falso)
  val myText: String = "Olá"         // Cadeia de caracteres (String)

  // Exibe os valores das variáveis
  println(myNum)
  println(myDoubleNum)
  println(myLetter)
  println(myBoolean)
  println(myText)
}
```

### Explicação do Código

- **fun main()**: A função principal, onde o código é executado.
- **println()**: Função que imprime um texto no console.
- **var**: Declara uma variável que pode ser modificada.
- **val**: Declara uma variável que é constante (não pode ser modificada).
- **Tipos de dados**: Int, Double, Char, Boolean, String são exemplos de tipos de dados usados para armazenar diferentes tipos de valores.

## Passo 3: Executando o Programa

Após colar o código no Replit:

1. Clique no botão **Run**.
2. O console exibirá a saída:

```
Olá Mundo
Edney
1975
5
5.99
D
true
Olá
```

## Conclusão

Neste tutorial, você aprendeu como escrever um programa básico em Kotlin, imprimir textos no console e declarar variáveis com diferentes tipos de dados. Para mais informações sobre Kotlin, você pode consultar a [documentação oficial](https://kotlinlang.org/docs/home.html) e continuar praticando no Replit.


# 4 - Operadores matemáticos Kotlin

https://github.com/profedney/cadernojava/blob/main/opmatematicos.kt

# 5 - Condição if else kotlin

https://github.com/profedney/cadernojava/blob/main/condicao.kt

* Atividade: Crie um programa kotlin que peça para o usuário digitar um número entre 1 e 7 , dependendo da resposta do usuário o programa responde com o nome do dia da semana correspondente, por exemplo 1 -> “Domingo”. Rode e teste o funcionamento do programa.
*Resposta: Este programa em Kotlin é um simples aplicativo de linha de comando que solicita ao usuário que digite um número entre 1 e 7, e em seguida, determina e exibe o dia da semana correspondente com base no número inserido. Aqui está o que acontece passo a passo:

O programa exibe a mensagem "digite um numero entre 1 e 7" no console.

O programa lê a entrada do usuário usando a função readLine() e armazena o valor em num1. O !! após readLine() indica que estamos supondo que o valor não será nulo, ou seja, estamos assumindo que o usuário fornecerá uma entrada válida.

O programa converte a entrada do usuário, que é uma string, em um número inteiro usando toInt() e armazena o resultado na variável dia.

Em seguida, o programa utiliza uma expressão when para determinar o dia da semana correspondente ao número inserido (dia). Cada caso (case) corresponde a um número de 1 a 7, e o programa associa o número a um nome de dia da semana. Se o número não estiver dentro desse intervalo, ele exibirá "Dia Inválido."

O programa utiliza duas maneiras diferentes de formatar a saída:

A primeira maneira concatena strings usando o operador + para combinar o texto e as variáveis, criando uma mensagem que mostra o número e o nome do dia da semana correspondente.
A segunda maneira usa a interpolação de strings no Kotlin, que permite que as variáveis sejam incorporadas diretamente no texto entre $ e {}.
Finalmente, o programa imprime a mensagem formatada na saída padrão duas vezes, uma vez para cada método de formatação.

Em resumo, o programa solicita um número de 1 a 7, determina o dia da semana correspondente e exibe uma mensagem formatada que mostra o número e o nome do dia da semana.

* código fonte: https://github.com/profedney/cadernojava/blob/main/qualdiadasemana.kt

Digite o seguinte código kotlin no novo arquivo:


     fun main (){
        println("digite um numero entre 1 e 7");
        var num1=readLine()!!
        var dia=num1.toInt()
        val result = when (dia) {
        1 -> "Domingo"
        2 -> "Segunda"
        3 -> "Terça"
        4 -> "Quarta"
        5 -> "Quinta"
        6 -> "Sexta"
        7 -> "Sábado"
        else -> "Dia Inválido."
        }
        //uma maneira é concatenar usando o sinal de +
        println("O numero: "+dia+", corresponde a: "+result)  
        //a outra maneira é usar osinal de $ para as variaveis
        println("O numero: $dia, corresponde a: $result")  
     }

Salve o arquivo com o nome "main.kt" em um local de sua escolha.


## 6 - Classes em kotlin

https://github.com/profedney/cadernojava/blob/main/classek.kt


## 7 - Classes em java

https://github.com/profedney/cadernojava/blob/main/classej.java

## 8 - Metodos Java

https://github.com/profedney/cadernojava/blob/main/Metodosj.java

## 9 - Variaveis booleana kotlin

https://github.com/profedney/cadernojava/blob/main/variaveisbooleana.kt

## 10 - Funções Kotlin

https://github.com/profedney/cadernojava/blob/main/funcoeskotlin.kt

## 11 - Funções kotlin (passando parâmetros e retornando

https://github.com/profedney/cadernojava/blob/main/funcoes3k.kt

## 12 - Classe e metodo kotlin

https://github.com/profedney/cadernojava/blob/main/classemetodokotlin.kt

## 13 - Tutorial Calculadora Kotlin

* Acesso app `replit.com`

Para programar uma calculadora 4 operações usando a linguagem Kotlin, faremos uso do app replit.com
Faça login no replit.com e em busque pela linguagem kotlin
crie um novo programa kotlin

coloque o código abaixo e dê play para ver o funcionamento:

     fun main(args: Array<String>) {
        // 1 - Faça um programa em kotlin que solicite dois numeros inteiros do usuario, o programa faz a soma desses números e exibe a resposta
  
       println("Qual seu nome?")
       var texto=readLine()!!
       println("Seja bem vindo " +texto)

       println("Digite um numero inteiro: ")
       var num1=readLine()!!
       var numero1=num1.toInt()
       println("Ok, digite outro numero: ")
       var num2=readLine()!!
       var numero2=num2.toInt()
       var soma=numero1+numero2
       println("A soma é: "+soma)
       //agora inclua as funcionalidades de subtração multiplicação e divisão
       var sub=numero1-numero2
       var multi=numero1*numero2
       var div=numero1/numero2
       println("A subtração é: "+ sub)
       println("A multiplicação é: "+ multi)
       println("A Divisão é: "+ div)
  
    }


* A função `println()` exibe uma mensagem na tela
* Em seguida a função `readLine()!!` solicita digitação do usuário e grava em uma variável
* a calculadora também solicita do usuário para digitar no teclado, mas todo dado digitado pelo usuário é entendido pelo interpretador kotlin como um dado `String`, ou seja como texto.
* É necessário então transformar o dado `String` para `Int` (inteiro) usando a função `.toInt()` como no exemplo `num1.toInt()`

código no repositório: https://github.com/profedney/cadernojava/blob/main/calculadorak.kt

## 14 - ATV 16 - raízes equação

Vamos fazer um programa em kotlin que solicite tres numeros reais(Double) do usuário, sendo os coeficientes da equação do segundo grau, a, b e c -> ax²+bx+c=0
O programa faz o cálculo e responde com as raízes da equação, x1 e x2

     //importar a biblioteca matematica para fazer raiz função sqrt()
     import kotlin.math.*
     //criar a função principal main
     fun main(){
       //pedir para usuario digitar os numeros
       println("Calculo das raizes de uma equação do segundo grau")
       println("ax²+bx+c=0")
       println("Digite o coeficiente de a: ")
       var num1=readLine()!!
       println("Digite o coeficiente de b: ")
       var num2=readLine()!!
       println("Digite o coeficiente de c: ")
       var num3=readLine()!!
       //exibir numeros digitados
       println("Você digitou a:"+num1+",b:"+num2+",c:"+num3)
       //os numero digitado são do tipo String, transformar em Double
       var a=num1.toDouble()
       var b=num2.toDouble()
       var c=num3.toDouble()

       println("numeros do tipo Double-> a:"+a+",b:"+b+",c:"+c)
       //calculo de delta
       var delta=b*b-(4*a*c)
       println("O delta é:"+delta)
       //calculo da raiz de delta
       var raizdelta=sqrt(delta)
       println("A raiz de delta é:"+raizdelta)
       //calculo x1
       var x1=(-b+raizdelta)/(2*a)
       println("x1:"+x1)
       //calculo x2
       var x2=(-b-raizdelta)/(2*a)
       println("x2:"+x2)
  
     }

link github: https://github.com/profedney/cadernojava/blob/main/equacaok.kt
















