[Retornar](OO)
|---|

# Lendo de um arquivo texto

* Para se Escrever um texto, Clique [Aqui](https://github.com/F4NT0/Java_Basics/wiki/Writing_Files)

A leitura de um arquivo texto é feito de forma similar a Escrever um arquivo texto, mas usando a Classe _BufferedReader_

* Escrevendo um Arquivo texto .txt comum:

```java
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.Files;
import java.io.IOException;
import java.io.PrintWriter;

public class Writing{
 public static void main(String args[]){
   Paths caminhoArquivo = Paths.get("Arquivo.txt") //Se não existir ele irá criar um
   try(PrintWriter escrever = new PrintWriter(Files.newBufferedWriter(caminhoArquivo, Charset.forName("utf8"))))
   {
     writer.println("Escrevendo em uma linha");
     writer.println("Escrevendo em outra linha");
   } 
   catch (IOException e){
     System.err.format("Erro de E/S: %s%n", e)
   }
 }
}
```

* Lendo esse arquivo texto:

```java


```