# Kolekcje i zbiory
Kolekcje i zbiory to jedne z najczęściej wykorzystywanych typów w Javi, jak i najpowszechniejszy typ generyczny używany przez programistów. W przeciwieństwie do tablic (`array`) które nie zmieniają swojej wielkosci, kolekcje takie jak Listy (`list`), zbiory (`set`) czy mapy (`map`) pozwalają na łatwe dodawanie i usuwanie elementów - z czego każda z nich spełnia inną rolę.

## Kolekcje i zbiory w Java
### Podstawowe własności kolekcji


### Listy (`List`)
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

### Mapy (`Map`)
Przykłady typów: `HashMap`

Mapy w Javie to struktury pozwalające na przechowywanie danych w układzie Klucz-Wartość. Pozwala to na szybkie dostanie się do odpowiedniej wartości, bez konieczności przeglądania całego zbioru - zasadniczo czas podstawowych operacji jest w mapach stały. Dodatkowo, `HashMap` jest typem nieposortowanym - nie zachowuje on kolejności elementów.

### Zbiory (`Set`)
Przykład typu: `HashSet`

Zbiory z idei przypominają listy, z tą różnicą że element może w nich występować *raz*. Podobnie jak HashMap, HashSet nie zachowuje kolejności elementów dodanych do niego (ciekawostką jest, że HashSet jest zaimplementowany przy użyciu HashMap).

## Wykorzystanie praktyczne
### Pamięć podręczna (Cache)
Jednym z dobrych (choć nie zawsze poprawnych z punktu widzenia architektonicznego aplikacji - ale to jest poza zakresem tego opisu) przykładów wykorzystania kolekcji są mechanizmy pamięci podręcznej.

Wyobraźmy sobie sytuację - posiadamy żródło danych które jest powolne, niewiele się zmienia, ale często wykonujemy do niego podobne zapytania. 

Dobrym rozwiązaniem w takim wypadku jest zastosowanie pamięci podręcznej (cacheing) - która będzie pobierała dane ze źródła tylko wtedy kiedy to będzie potrzebne. Mechanizm taki można łatwo oprzeć o mapy (a dokładniej typ `HashMap`).