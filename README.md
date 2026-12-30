# Sign Offhand Switcher

Mod klientowy Fabric dla Minecraft Java 1.21.4.

## Działanie
Podczas edycji tabliczki naciśnij **L**. Mod wysyła do serwera standardową akcję
Minecrafta `SWAP_ITEM_WITH_OFFHAND`, czyli zamienia przedmioty między główną
ręką i drugą ręką. Okno edycji tabliczki pozostaje otwarte, a litera `l` nie
zostaje wpisana do tekstu.

## Budowanie
Wymagane: Java 21 i Gradle.

W katalogu projektu uruchom:
- Windows: `gradle.bat build`
- Linux/macOS: `gradle build`

Gotowy plik JAR znajdziesz w `build/libs/`.

## Instalacja
Włóż JAR do folderu `.minecraft/mods`. Wymagany jest Fabric Loader 1.21.4.
Mod działa po stronie klienta; na serwerze musi być dozwolona standardowa
synchronizacja ekwipunku.
