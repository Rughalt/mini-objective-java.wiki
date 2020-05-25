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
stringList.add("Element 4");
stringList.add("Element 5");
stringList.add("Element 6");

// Pobieranie elementu z listy
String elementFromList = stringList.get(0);
System.out.println(elementFromList);

// Operacje strumieniowe (uwaga na wyrażenie lambda!)
stringList.forEach(System.out::println);
```

```
/Library/Java/JavaVirtualMachines/openjdk-11.0.2.jdk/Contents/Home/bin/java...
Element 1
Element 1
Element 2
Element 4
Element 5
Element 6
```

### Mapy (`Map`)
Przykłady typów: `HashMap`

Mapy w Javie to struktury pozwalające na przechowywanie danych w układzie Klucz-Wartość. Pozwala to na szybkie dostanie się do odpowiedniej wartości, bez konieczności przeglądania całego zbioru - zasadniczo czas podstawowych operacji jest w mapach stały. Dodatkowo, `HashMap` jest typem nieposortowanym - nie zachowuje on kolejności elementów.

```java
// Deklaracja mapy przechowującej obiekty typu Integer z kluczem typu String
Map<String,Integer> stringToIntegetMap = new HashMap<>();

// Dodawanie elementów do mapy
stringToIntegetMap.put("Element 1",1);
stringToIntegetMap.put("Element 2",2);
stringToIntegetMap.put("Element 4",3);
stringToIntegetMap.put("Element 5",4);
stringToIntegetMap.put("Element 6",5);

// Pobieranie elementu z mapy
Integer elementFromMap = stringToIntegetMap.get("Element 4");
System.out.println("Element pod kluczem 'Element 4': " + elementFromMap);

// Operacje strumieniowe (uwaga na wyrażenie lambda!)
stringToIntegetMap.forEach((k, v) -> System.out.printf("Key: %s, Value %s\n", k, v));
```
```
/Library/Java/JavaVirtualMachines/openjdk-11.0.2.jdk/Contents/Home/bin/java...
Element pod kluczem 'Element 4': 3
Key: Element 1, Value 1
Key: Element 2, Value 2
Key: Element 5, Value 4
Key: Element 4, Value 3
Key: Element 6, Value 5
```
### Zbiory (`Set`)
Przykład typu: `HashSet`

Zbiory z idei przypominają listy, z tą różnicą że element może w nich występować *raz*. Podobnie jak HashMap, HashSet nie zachowuje kolejności elementów dodanych do niego (ciekawostką jest, że HashSet jest zaimplementowany przy użyciu HashMap).

```java
// Deklaracja zbioru przechowującej obiekty typu string
Set<String> stringSet = new HashSet<String>();

// Dodawanie elementów do zbioru
stringSet.add("Element 1");
stringSet.add("Element 4");
stringSet.add("Element 2");
stringSet.add("Element 5");
stringSet.add("Element 90");

// Operacje strumieniowe (uwaga na wyrażenie lambda!)
stringSet.forEach(System.out::println);
```
```
/Library/Java/JavaVirtualMachines/openjdk-11.0.2.jdk/Contents/Home/bin/java...
Element 1
Element 2
Element 5
Element 4
Element 90
```
## Wykorzystanie praktyczne
### Pamięć podręczna (Cache)
Jednym z dobrych (choć nie zawsze poprawnych z punktu widzenia architektonicznego aplikacji - ale to jest poza zakresem tego opisu) przykładów wykorzystania kolekcji są mechanizmy pamięci podręcznej.

Wyobraźmy sobie sytuację - posiadamy żródło danych które jest powolne, niewiele się zmienia, ale często wykonujemy do niego podobne zapytania. 

Dobrym rozwiązaniem w takim wypadku jest zastosowanie pamięci podręcznej (cacheing) - która będzie pobierała dane ze źródła tylko wtedy kiedy to będzie potrzebne. Mechanizm taki można łatwo oprzeć o mapy (a dokładniej typ `HashMap`). Załóżmy więc przykład funkcji `getDataById(Integer id)`:

```java
/***
* Pobiera daną z bazy, często używane.
*/
public DataClass getDataById(Integer id) {
    return someRepository.findOneById(id) // Zajmuje bardzo dużo czasu...
}
```

Jeżeli wiemy, że a) często wykorzystujemy funkcję żeby dostać się do podobnych danych, z różnych miejsc i b) mamy wystarczająca ilość pamięci w systemie aby przechowywać dane - możemy przepisać funckję tak aby zrobić prosty mechanizm cacheowania:

```java
HashMap<Integer, DataClass> dataCache = new HashMap<>();

/***
* Pobiera daną z bazy, często używane. Pobiera daną tylko za pierwszym razem dla danego id.
*/
public DataClass getDataById(Integer id) {
    if (!dataCache.containsKey(id))
        dataCache.put(id, someRepository.findOneById(id))
    return dataCache.get(id);
}
```