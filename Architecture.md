A dokumentum célja bemutatni a projekt architecturáját.

A softverünk folyamata: - node server
                        - web frontend
                        - Android frontend
                        - mysql Adatbázis

Android REST service-en keresztul  kommunikal a Java REST serverrel
A webfrontend  REST  services-en keresztül komunikál a Java REST serverrel
A Java REST server  mysql protokollal komunikál az adatbázissal 


Jelentős döntések: 
- Programozási nyelv Java(Android)
- Java REST server használata (jersey-server, jersey-json)
- Kommunikáció REST service-ekkel  
- SQL adatbázis használata
- Git verziókövető rendszer használata
- Android 7.0-től kezdődően müködőjön 

Kommunikációs diagramm
[[images/communication.PNG]] 

Komponens diagramm
[[images/component.PNG]]

