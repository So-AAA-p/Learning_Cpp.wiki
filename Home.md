# **C++ Erklärungen - easy formuliert :3**
## Includes
* `#include <iostream>` -> braucht man für alle Outputs/Inputs in der Konsole
***
* `#include <ctime>`-> braucht man, um time() benutzen zu können 


## Console 
### `cout`: console output

### `cin`: console input

beide brauchen meistens noch `std::` prefix davor (standard)
z.B.: `std::cout << "Welcome to Rock - Paper - Scissors!! :3 \n";`
> `\n` (Charakter) macht einen Zeilenbruch; `std::endl` (Manipulator) kann auch stattdessen verwendet werden (leert Buffer = Text erscheint direkt, sicherer)

> die Pfeile `<<` und `>>` signalisieren in welche Richtung die Daten fließen (in die Konsole und schließlich von dieser ausgegeben (`cout << "Text"`) oder aus der Konsole raus und in einer Variable gespeichert (`cin >> variable`))

## **Random Zeug**
### `srand()`
### `rand()`
