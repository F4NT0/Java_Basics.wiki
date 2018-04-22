|[Retornar](OO)
|---|

# Interfaces

* Em java, Interfaces são tipos de referência que só podem conter:
    * Constantes
    * Assinaturas de Métodos(Sem implementação)
    * Dois tipos especiais de Métodos(default e static)
* Interfaces definem como se dá a interação mas sem especificar a implementação
* Colocamos o nome dos Métodos na classe interface e alterar em cada outra classe implementada
* para implementar a classe interface usamos a palavra reservada **implements**
```java
//classe interface:

interface Imprimivel
{
  void imprimir();
}

//conectando a classe interface em outra classe

public class TesteDeClasse implements Imprimivel{
 ...
 //alterando o Método definido na Classe Interface
 public void imprimir(){
  System.out.println("Saida de texto"); //pode ser o que quiser aqui
  }
}
```

