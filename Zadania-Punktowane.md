# Jak skutecznie usiąść do rozwiazania
Poniższa instrukcja napisana jest w oparciu o pierwsze zadanie punktowane z roku 2018/2019, ale można ją zaaplikować do każdego zadania punktowanego. 

## Utwórz projekt w IntelliJ IDEA

Na potrzeby wykonania zadania punktowanego, najwygodniej utworzyć czysty projekt w IntelliJ IDEA.

![Tworzenie projektu w IntelliJ Idea](https://github.com/Rughalt/mini-objective-java/blob/master/docs/images/create-project.gif?raw=true)

Istotne ustawienia podczas tworzenia projektu:
- Java 11 (do pobrania ze strony https://docs.aws.amazon.com/corretto/index.html, dystrybucja Amazon Coretto)
- Brak wybranego template aplikacji

## Dodaj plik z testami 
Następnie musimy dodać plik z testami jednostkowymi do projektu. Najprościej dodać go w głównym katalogu ze źródłami (katalog src) a następnie wykorzystując pomoc ze strony środowiska (`ALT+Enter`) przenieść go do odpowiedniego pakietu.

![Dodawanie pliku z testami](https://github.com/Rughalt/mini-objective-java/blob/master/docs/images/add-test-file.gif?raw=true)

Po dodaniu pliku możemy przystąpić do głównej części - utworzenia klas z rozwiązaniami.

## Tworzenie klas z rozwiązaniami

Tworzenie klas z rozwiązaniami można wykonać albo ręcznie - korzystając z menu kontekstowego pakietu testów, albo wykorzystując skrót klawiszowy `ALT+Enter` na zaznaczonych na czerwono elementach. 

![Generowanie klas](https://github.com/Rughalt/mini-objective-java/blob/master/docs/images/generate-class.gif?raw=true)

> UWAGA! IntelliJ nie zawsze jest w stanie w 100% poprawnie wydedukować jaką sygnaturę funkcji utworzyć, dlatego zawsze należy sprawdzić czy wygenerowany kod jest poprawny!


## Praca nad projektem
Praca nad zadaniem punktowanym w ogólności powinna przebiegać tak:

* Zobacz które części zadania są dla wg. Ciebie najprostsze. Nie musisz wykonywać wszystkiego po kolej - nie warto na początku tracić czasu w części co do której nie masz pomysłu, a możesz w tym czasie zrobić inne zadania.
> UWAGA! Część testów może być _zblokowana_ - i punkty otrzymasz dopiero za zrobienie całego bloku. Zwróć na to uwagę - będzie to oznaczone w pliku z testami.
* Zawsze uruchamiaj testy w trybie debug, korzystaj z breakpointów, funkcji Evaluate Expression w IntelliJ IDEA

### Uruchamianie testów w trybie debug
Aby uruchomić testy w trybie debug, kliknij na strzałkę przy nazwie klasy z testami i wybierz odpowiednią opcję z menu kontekstowego.
![Uruchamianie testów](https://github.com/Rughalt/mini-objective-java/blob/master/docs/images/debug-all-tests.png?raw=true)

