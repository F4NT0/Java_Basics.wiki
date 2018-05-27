[Retornar](OO)
|---|

# Conjuntos em Java

## Conjuntos

* Um conjunto permite armazenar objetos distintos
    * Não existem elementos duplicados
    * Não existe a noção explícita de chave ou ordem

* Definição Matemática dos Conjuntos em Java
   * União = addAll()
   * Intersecção = retainAll()
   * Diferença = removeAll()
   * Contém = containsAll()
* Tendo também na computação os Métodos básicos como:
   * adicionar um por vez = add()
   * remover um por vez = remove()
   * ver o tamanho = size()

* Como funcionam esses métodos em um conjunto:

Operação | Saída | Conjunto | Observação
---------|-------|---------|------------
add(5)   | true  | {5} | o Conjunto **é iniciado vazio** e agora foi **colocado um primeiro valor**
add(8)   | true  | {5,8}| Todos os novos valores adicionados **serão colocados a direita**
addAll({3,4,6})| true | {5,8,3,4,6} | Podemos **colocar mais de um valor ao mesmo tempo**, adicionados a direita
add(5)  | false | {5,8,3,4,6} | **Não** podemos colocar um valor que já existe dentro do conjunto
containsAll({3,5,6}) | true | {5,8,3,4,6} | Por existirem tais valores no conjunto, o método retorna _true_
containsAll({1,2}) | false | {5,8,3,4,6} | Como não existem nenhum elemento no conjunto, retorna _false_
remove(5) | true | {8,3,4,6} | O método retorna _true_ se o elemento existir e o **exclui** do conjunto
removeAll({8,3,4}) | true | {6} | Se os elementos existirem no conjunto, serão deletados
size() | 1 | {6} | O método size retorna **quantos** elementos existem dentro do conjunto
addAll({1,2,3,4,5}) | true | {1,2,3,4,5,6} |
retainAll({1,2,3}) | true | {1,2,3} | Esse método somente irá pegar os valores existentes que você pediu 

Nós iremos ver mais sobre isso na Parte da API de Java [Aqui]()