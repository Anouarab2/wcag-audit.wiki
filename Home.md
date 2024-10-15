Welcome to the wcag-audit wiki!
ik heb gekozen voor de website van gemeente zaanstad. de lighthouse test geeft 24 passed audits, 31 niet van toepassing en 10 dingen om handmatig te checken
![2954DC0C-CA26-4934-8633-C8F6A418CD2D_1_201_a](https://github.com/user-attachments/assets/87b04af5-c9b7-4f95-b21f-4af39074d53d)

het eerste probleem is "Links do not have a discernible name" dit kan betekenen dat de link niet gelezen kan worden door een screen reader.
dit probleem kan opgelost worden met een aria label

het tweede probleem is "Heading elements are not in a sequentially-descending order" dit laat weten dat er een onjuiste volgorde is gebruitk van heading elementen. dit probleem is op te lossen in code door geen heading elementen over te slaan.

testen met keyboard: de site is goed doorloopbaar met tab en shift tab en alles wat interactief is valt op te klikken met enter

testen met screenreader: het navigeren vam de site werkt ook met een screenreader, deze leest op wat er gebeurt en je kan naar de verschillende paginas. niet alle fotos hebben een alt element.

testen interactive elements: de links hebben een andere kleur of een pijltje om aan te geven dat je erop kan klikken, verder hebben ze ook een hover effect die de kleur verandert of ze groter maakt.

testen headings and landmarks: met de screenreader kan je skippen naar de volgende heading met control option command h en dit werkt.


