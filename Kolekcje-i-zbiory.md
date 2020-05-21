# Kolekcje i zbiory
Kolekcje i zbiory to jedne z najczęściej wykorzystywanych typów w Javi, jak i najpowszechniejszy typ generyczny używany przez programistów. W przeciwieństwie do tablic (`array`) które nie zmieniają swojej wielkosci, kolekcje takie jak Listy (`list`), zbiory (`set`) czy mapy (`map`) pozwalają na łatwe dodawanie i usuwanie elementów - z czego każda z nich spełnia inną rolę.

## Listy (`List`)
Przykłady typów: `LinkedList`, `ArrayList`

Listy to najprostsze z kolekcji. Lista zawiera obiekty danego typu, i pozwala na dodawanie elementów do siebie oraz ich usuwanie. Pozwalają także na dostęp do elementów oraz operacje strumieniowe na elementach. Co ważne, do listy można wielokrotnie dodać ten sam obiekt, i pojawi się o w liście wielokrotnie.

```java
// Deklaracja listy przechowującej obiekty typu string
List<String> stringList = new ArrayList<String>(); 

// Dodawanie elementów do listy
stringList.add("Element 1");
stringList.add("Element 2");

// Pobieranie elementu z listy
String elementFromList = stringList.get(0);

// Operacje strumieniowe (uwaga na wyrażenie lambda!)
elementFromList.stream().forEach(elem -> System.out.println(elem))

```