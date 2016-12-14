A dokumentum célja: A dokumentum a projekt implementációjának technikai részleteiről számol be.

Tervezési minták:
 - Singleton: Backend részen, az entityManager-t Singleton tervezési minta használatával hozzuk létre, annak érdekében, hogy csak 1 példányt használjunk.

i. Kivalasztott Komponens: Backend(REST Server)
ii. A felsorolt osztályok mindegyike a Backend komponenshez tartozik.

Fontos osztályok:
 - Entity-k (A céljuk, hogy az Entitymanager az adatbázisból kiolvasott adatokat , rámeppeli Entity objektumokra):
   - Answer, Position, Question, QuestionType

 - DTO-k (Célja, hogy ilyen objektumokba tömörítve küldözgetjük az adatokat különböző layer-ek vagy komponensek között):
   - QuestionCardDTO

- Persistence(Ez felel az adatok perzisztenciájának a biztositásáról):
  - Entitymanager

- RestService(Ez alkotja a REST server-t. Az IRestService egy interfész, tartalmazza, azokat a metódusokat, amelyeket minden Rest Service osztálynak implementálnia kell.):
   - IRestService
   - AnswerService, PositionService, QuestionService, QuestionTypeService
   - QuestionCardService

i. Szekvencia: Az interjuztato, miutan elinditja az alkalmazast,  betoltodnek a palyazni kivant poziciok.
 Backlogon ezt a 3  task tartalmazza.

Osztály diagramm
[[images/class1.PNG]]

Szekvencia diagramm
[[images/sequence.png]]