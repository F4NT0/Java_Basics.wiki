|[Retornar](OO)
|---|

# Listas  

* Lista é uma coleção de elementos que possuem uma Relação de ordem linear entre eles.

* Operações que se podem se fazer com Listas:
    * Inserção -> add
    * Remoção -> remove
    * Consulta sobre o valor de um elemento -> get
    * Alteração de um elemento -> set

* Uma lista, diferente de um arranjo(array),pode variar de tamanho, podendo aumentar ou diminuir

* Uma implementação bem conhecida é a ArrayList 


## ArrayList:

* Para implementar uma ArrayList, se deve importar o pacote do java:

```java
import java.util.ArrayList;
```

* Construtores do ArrayList:

```java

//para criar um ArrayList de posição definida(10 posições)
ArrayList<tipo> nomedoArrayList = new ArrayList<tipo>(); 

//para criar um ArrayList onde se define o tamanho
ArrayList<tipo> nomeArrayList = new ArrayList<tipo>(20); //criamos com 20 posições

```

* Para adicionar elementos ao ArrayList:
   * Utilizaremos o Método get() para adicionar valores e objetos ao ArrayList

```java
//cria-se um ArrayList:
ArrayList<Integer> numero = new ArrayList<Integer>(10);

//Forma 1: adicionar valores de variáveis direto no ArrayList

int valor1 = 5; //valor criado

numero.get(valor1);

//Forma 2: adicionar valores a partir de um for:

for(int i = 0 ; i < numero.size() ; i++){
   numero.get(i); //cada valor de i sera armazenado
}
```

* 

