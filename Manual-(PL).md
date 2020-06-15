# Wymagania
- .NET Core 3.1 Runtime ([Ubuntu](https://docs.microsoft.com/en-us/dotnet/core/install/linux-ubuntu), [Windows](https://dotnet.microsoft.com/download/dotnet-core/current/runtime))
- [npm](https://www.npmjs.com/get-npm)

# Interfejs użytkownika
## Strona główna

[[images/main-page-marked.png]]

1. Dedykowana podstrona do dodawania nowych plików.
2. Popup umożliwiający edycję tagu oraz jego powiązań z innymi tagami.
3. Pole pozwalające na wyszukiwanie mediów na podstawie tagów oraz przedziału czasowego.
4. Wykres pokazujący ilość dodanych mediów w zależności od czasu.

## Podstrona ze znalezionym medium

[[images/media-browse-with-shown-media-options-marked.png]]

1. Przycisk wysuwający pasek boczny z listą tagów oraz historią rewizji medium.
2. Przycisk menu opcji.
3. Przycisk umożliwiający oznaczenie medium jako ulubione.
4. Przycisk umożliwiający włączenie/wyłączenie automatycznego zapętlania filmów.
5. Przycisk służący do wyciszania filmów.
6. Przycisk otwierający popup do rewizji medium.

## Dodawanie mediów

[[images/upload-page.PNG]]

1. Należy wybrać plik z dysku - odblokowuje to resztę pól.
2. W polu Tags można dodać tagi najlepiej opisujące wybrane medium. Można dodawać tagi, które nie występują na liście sugestii - zostaną one dodane do bazy przy dodaniu medium.
3. W polu properties można oznaczyć medium jako prywatne - będzie wtedy wyświetlane tylko dla użytkownika, który je dodał.
4. W polu Actions znajduje się przycisk Deduce Tags - pozwala na dodanie tagów na podstawie nazwy pliku.

## Rewizja mediów

[[images/media-revision.PNG]]

1. W polu Media Tags można dodać lub usunąć tagi opisujące dane medium.
2. Przycisk Reset Tags przywraca listę tagów do formy przed wprowadzeniem niezapisanych zmian.

## Edycja tagów

[[images/tag-relationships-before-tag-selection.PNG]]

1. W polu Selected Tag można wybrać tag do edycji.
2. W polu New Name można wybrać nową nazwę dla tagu.
3. W polu Description można edytować opis tagu.
4. W polach All Successors i All Ancestors wyświetlają się odpowiednio wszyscy potomkowie i przodkowie tagu. Z poziomu edytowanego tagu nie można bezpośrednio wpływać na nich (można pośrednio poprzez zmiany rodziców oraz dzieci tagu).
5. W polach Children i Parents wyświetlają się odpowiednio dzieci i rodzice tagu. Można ich dodawać oraz usuwać.
6. Przycisk Reset przywraca edytowany tag do formy przed wprowadzeniem niezapisanych zmian.
