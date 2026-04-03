## `#include <iostream>` 
-> braucht man für alle Outputs/Inputs in der Konsole


## `#include <ctime>`
-> braucht man, um `time()` benutzen zu können 

> `time(0)` und `time(NULL)` geben die Systemzeit, die seit dem 01.01.1970 vergangen sind, in Sekunden wieder (z.B.: 1712215042)

> **01.01.1970**? _But why?_ 🐧  ➜  Bei der Entwicklung des Betriebssystems Unix (Urvater von Linux und macOS) Ende der 60-er brauchte man einen Startpunkt für die Zeitrechnung, man entschied sich für den 01.01.1970 cause why not? Dieses Datum wird als "Urknall" der Zeitrechnung oder auch "Unix Epoche" bezeichnet! 


### !! `#include <ctime>` funktioniert zwar, aber wird in der Praxis meistens nicht mehr benutzt, stattdessen `#include <chrono>` (viel präziser) ⤵︎


## `#include <chrono>`
_to be added..._
