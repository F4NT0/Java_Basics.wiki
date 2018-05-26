[Retornar](OO)
|---|

# Escrevendo arquivos texto em Java

Define-se arquivo texto como um arquivo onde a informação é organizada linha a linha, ou seja, a informação é gravada de forma textual(legível em qualquer editor). Normalmente se considera duas possibilidades nesse tipo de arquivo.

* **Forma Livre:** 
   * É um texto escrito de forma livre no arquivo, sem uma regra de contrução

```
Isto é um texto de forma livre
Onde tudo que escrevo tem um conteudo e formato diferente
1,2,3,4,5
```

* **Formatado:** 
  * Cada linha é um registo bem definido e construido
  * Um exemplo é um arquivo .csv

```
Nome;DataNasc;CPF
Ana Freitas;08/10/2017;123456656.12
Paulo Fagundes;09/10/1998;987654321.02 
```

## Classes para escrever um arquivo texto

1. Classe **BufferedWriter**:
   * Oferece acesso de alto desempenho para gravação de arquivo texto
2. Classe **PrintWriter**:
   * É a classe do objeto out de System, ou seja, permite _println_ e outros.

## Escrevendo um arquivo .txt

Usaremos um bloco _try_ com recursos para simplificar o tratamento de exceções, como abaixo:

```java
Paths path1 = Paths.get("teste.txt");
try(PrintWriter escrevendo = new PrintWriter(Files.newBufferedWriter(path1,Charset.forName("utf8")))){
 writer.println("Escrevendo uma linha de texto");
 writer.println("Escrevendo outra linha de texto");
}
catch(IOException e){
 System.err.format("Erro de Entrada e Saida: %s%n", e);
}
```
No código acima, o símbolo **%s** serve para gravar uma String e **%n** grava um caractere de nova linha

Normalmente essa construção é um padrão para escrever arquivos de texto, mas pode ser moldado.

Criamos no Exemplo acima um _BufferedWriter_ através do método Files.newBufferedWriter e usando o mesmo objeto, criamos um _PrintWriter_. Isso é necessário porque a classe BufferedWriter só oferece métodos para escrever caracteres e Strings, enquanto a PrintWriter tem toda a funcionalidade do println, entre outros. 

## Escrevendo um arquivo .csv

Irei utilizar o arquivo .csv para mostrar como se escreve em um arquivo de texto formatado, que são Strings separadas por um caractere específico(Vírgula ou ponto e Vírgula).

Imagine que tenha uma classe, onde tenha entr

```java
//Iremos colocar as informações em um arquivo .txt em formato em .csv
Paths path1 = Paths.get("dados.txt");
try (PrintWriter writer = new PrintWriter(Files.newBufferedWriter(path1, Charset.forName("utf8")))){
 writer.format("%s;%s;%s%n", p.getNome(), p.getData(), p.getCPF());
}
```
