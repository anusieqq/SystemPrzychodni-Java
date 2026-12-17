# System przychodni — Java

Aplikacja wspierająca obsługę przychodni, napisana w **Javie** i budowana **Mavenem**, z logowaniem użytkowników o różnych rolach.

### Zakres projektu

- Role użytkowników: administrator, lekarz, recepcjonista, pacjent.
- Dane: pacjenci, lekarze, wizyty, recepty, skierowania, wyniki badań i zwolnienia.
- Przechowywanie danych w plikach oraz serializowanym pliku danych kliniki.
- Dokumentacja projektowa w repozytorium: diagram klas, diagram przypadków użycia, diagram aktywności, sekwencji, komponentów i warstw systemu.

### Technologie

Java, Maven, modelowanie UML, projektowanie warstwowe.

### Co pokazuje ten projekt

Projektowanie aplikacji biznesowej od analizy wymagań i diagramów po implementację, z podziałem na role i warstwy systemu.

### Jak pobrać i uruchomić

```bash
git clone https://github.com/anusieqq/SystemPrzychodni-Java.git
cd SystemPrzychodni-Java
```

Wymagana Java 17+ i Maven. Zbuduj projekt poleceniem `mvn compile`, a następnie uruchom klasę `org.example.ClinicLoginApp` (np. z IntelliJ IDEA). Dane testowe znajdują się w folderze `data/`.
