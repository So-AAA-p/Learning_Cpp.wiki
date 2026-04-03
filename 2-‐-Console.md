## Inputs und Outputs
### `cout`: console output
### `cin`: console input

beide brauchen meistens noch den `std::` prefix davor (standard)
z.B.: `std::cout << "Welcome to Rock - Paper - Scissors!! :3 \n";`
> `\n` (Charakter) macht einen Zeilenbruch; `std::endl` (Manipulator) kann auch stattdessen verwendet werden (leert Buffer = Text erscheint direkt, sicherer)

> die Pfeile `<<` und `>>` signalisieren in welche Richtung die Daten fließen (in die Konsole und schließlich von dieser ausgegeben (`cout << "Text"`) **ODER** aus der Konsole raus und in einer Variable gespeichert (`cin >> variable`))