# Caderno Java

## 1- java - Olá Mundo

     public class Ola {
       public static void main(String[] args) {
         System.out.println("Olá Mundo");
       }
     }

## 2- Variaveis java

https://github.com/profedney/cadernojava/blob/main/Main.java

## 3 - Ola Mundo Kotlin e variaveis

https://github.com/profedney/cadernojava/blob/main/main.kt

## 4 - Operadores matemáticos Kotlin

https://github.com/profedney/cadernojava/blob/main/opmatematicos.kt

## 5 - Condição if else kotlin

https://github.com/profedney/cadernojava/blob/main/condicao.kt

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
















