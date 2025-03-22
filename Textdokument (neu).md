# <p align="center">1. Entwurf IP-2</p>

<p align="center">
Gemeinsam überarbeitet<br>
SS-25<br>
HFT Stuttgart</p>

## <span style="color:#0070c0"><b>Allgemeines:</b></span>

Gold = übergreifende Währung für Charakter Upgrades

XP = Währung innerhalb eines Spiels

Das Spiel besteht aus mehreren Wellen, die mit fortlaufendem Spielfortschritt schwerer werden. Alle 3 Wellen gelangt der Spieler in den Shop.

<span style="text-decoration: underline; text-decoration-color: yellow;">Gelb = Optionale Features (abhängig von der verfügbaren Zeit)</span>

## <span style="color:#0070c0"><b>Gegner</b></span>

### **Bewegung / Verhalten:**

\- Laufen direkt auf den Spieler zu, ohne komplexes Pathfinding.

\- In höheren Wellen steigt der Schwierigkeitsgrad → Gegner haben mehr Leben, sind schneller etc.

\- Verschiedenes Movement je Gegnertyp.

### **Angriffstypen:**

\- Primär Nahkampf (Schlagen, Beißen, Rammen etc.)

\- Später auch Fernkampf (Pfeile, Magie, Projektile)

\- Spezialgegner/Bosse mit besonderen Attacken. z.B.: Explosionsangriffen / Area Damage / Spawnen von zusätzlichen Gegner um sich herum / Sprungangriffe nach vorne / erhöhte Angriffsgeschwindigkeit etc.

\- Spezialgegner/Bosse haben ein einzigartiges Design so dass sie klar unterscheidbar sind.

\- Verschiedene Ranges (es gibt Gegner, die am Rand stehen, “Base“ um sich haben etc.)

### **Eigenschaften:**

\- Unterschiedliche Lebenspunkte, Schadenswerte, Angriffsgeschwindigkeiten, Bewegungsgeschwindigkeiten, und Special Attacks

\- Spezialgegner/Bosse mit besonderen Fähigkeiten wie Schild oder Heilung anderer Gegner

\- Spawnrate variiert je nach aktueller Anzahl der Gegner (aber konstant :) )

🡪 Gibt es aktuell Wenige Gegner so erhöht sich die Spawnrate, gibt es viel verringert sie sich

### **Belohnungen:**

\- Der Spieler erhält XP pro Kill, schwerere Gegner geben mehr XP

<span style="text-decoration: underline; text-decoration-color: yellow;">- Seltene Spezial-Items können bei schwierigen Gegnern droppen (wie Nuke, doppelte Punkte oder temporäre Buffs (durch Tränke etc) )</span>


<span style="text-decoration: underline; text-decoration-color: yellow;">- Spezialitems bleiben bis zum Ende der Welle liegen</span>


## <span style="color:#0070c0"><b>Player</b></span>

### **Inventar:**

\- Während der Wellen stehen stets alle Waffenslots zur Verfügung

### **Level:**

\- Spieler startet immer bei Welle 1.

\- Kein übergreifendes Leveln zwischen Spielen (außer Gold für den Charakter-Upgrades)

### **Basiswerte:**

\- Leben: Startwert von 100 HP, kann durch Stats erhöht werden

\- Geschwindigkeit und andere Stats des Charakters: kann durch XP im Shop oder Gold im Charakter-Hauptmenü verbessert werden

\- Stats und deren Upgrades sind für jeden Charakter individuell

### <span style="text-decoration: underline; text-decoration-color: yellow;"><b>Spezialfähigkeiten:</b></span>

<span style="text-decoration: underline; text-decoration-color: yellow;">- Einige Charaktere besitzen Spezialfähigkeiten (z. B. Heilung, Explosionen, Schutzschild)</span>

<span style="text-decoration: underline; text-decoration-color: yellow;">- Spezialfähigkeit kann einmal pro “Runde“ (eine Runde ist der Zeitraum zwischen den Shop besuchen) eingesetzt werden und sollte nicht zu stark sein. Nach jedem Shop-Besuch wird sie erneut aufgeladen</span>


## <span style="color:#0070c0"><b>Shop System</b></span>

### **Wie bekommt man neue Waffen?:**

\- Nach jedem Bosskampf wählt man eine von drei zufälligen Waffen aus

### **Wie verbessert man Stats und Waffen?:**

\-

### **Zugriff:**

\- Nach einem Bosskampf gelangt man automatisch in den Shop

\- Im Singleplayer schließt der Shop automatisch nach einer einer Minute, oder jederzeit durch einen Button

\- Bei der Waffenauswahl hat man 10 Sek. Zeit um eine der drei Waffen zu wählen, Ansonsten wird zufällig eine der drei ausgewählt

\- Im Multiplayer läuft ein 10 Sek. Timer ab, sobald mindestens 50 % der Spieler auf „Fertig“ geklickt haben

### **Währung:**

\- Nur In Game Währung (XP / Gold) kann verwendet werden (kein Echtgeld)

\- XP wird durch Kills und spezielle Drops verdient

\- Multiplayer: XP ist spielerindividuell und kann nicht getauscht werden

\- XP wird pro Kill verdient, Bosse nach allen 3 Wellen geben Gold

### **Kaufmöglichkeiten:**

\- Stats und Waffen-Upgrades sind auf ein maximum limitiert

\- Alle Charaktere haben Zugriff auf dieselben Käufe, aber bestimmte Klassen erhalten spezifische Vorteile (z. B. ein Bogenschütze hat bei leichten Fernkampfwaffen dauerhaft +5 Reichweite, +10 Schussgeschwindigkeit usw.)

\- Nach jedem Boss werden 2 Menüs mit jeweils 3 Items angezeigt:

🡪 Menü 1: Neue Waffe auswählen (man muss genau eine auswählen)

🡪 Menü 2: Stats oder Waffe im Besitz verbessern (null oder eine Auswahl). Wenn man es sich leisten kann, kann man ein mal erneut “würfeln“ und nach den selben regeln auswählen

- Neue Waffen sind kostenlos, Upgrades kosten XP, mit zunehmender Stufe teurer

## <span style="color:#0070c0"><b>Charaktere</b></span>

\- Es gibt unterschiedliche Charaktere mit individuellen Stärken und Schwächen

\- Manche haben mehr Leben, andere mehr Angriffskraft oder schnellere Bewegung usw.

\- Charakter wählt man am Anfang im Startmenü aus und behält ihn bis zum Ende

\- Zu Beginn besitzt man lediglich einen Charakter. Später kann man mit Gold weitere freischalten

\- In game gesammeltes Gold wird nach jedem Spiel addiert und gesammelt. Damit kann man dann neue Charaktere freischalten. Bedingung ist, dass man mindestens bis zum Endlos-Modus gespielt hat

\- Charakter-Stats können mit Gold einzeln im Menü gelevelt werden

## <span style="color:#0070c0"><b>Items</b></span>

### **Waffen:**

\- Es gibt Nahkampf und Fernkampfwaffen

\- Waffen haben: Reichweite, Angriffsgeschwindigkeit, Schaden, Gewicht (hohes Gewicht verlangsamt Movement)

## <span style="color:#0070c0"><b>Spielablauf</b></span>

### **Wellen:**

\- Nach einer sich steigernden Anzahl an Wellen gibt es einen Bosskampf, dann gelangt man in den Shop um Ausrüstung und Upgrades zu kaufen

\- Die Intensität der einzelnen Wellen nimmt zu (ähnlich COD Zombies) → höhere Intensität bedeutet mehr Gegner / schwerere Gegner / mehr Mini-Bosse usw.

\- Vor dem Shop und nachdem man den Boss besiegt hat, bekommt man eine neue Waffe. Dabei trifft man eine Auswahl aus 3 Waffen (siehe 

### **Kaufmöglichkeiten**)

\- Vor jedem Shop-Besuch gibt es einen Mini-Boss, für dessen Kill man Gold bekommt

### **Wellen:**

\- Eine Welle ist beendet, wenn die Zeit abgelaufen ist (z. B. 30 Sekunden)

\- Nach jeder Welle gibt es eine kurze Pause (5 Sekunden), bevor die nächste beginnt

\- In welcher Welle man sich befindet, wird im HUD angezeigt

### **Modi:**

\- <p>Standardmodus geht ca. 15 min, <span style="text-decoration: underline; text-decoration-color: yellow;">danach kann man sich entscheiden, ob man weiterspielt oder beendet</span></p>


<p style="text-decoration: underline; text-decoration-color: yellow;">- Endlosmodus nach 15 min → unendlich viele Wellen mit steigendem Schwierigkeitsgrad</p>

## <span style="color:#0070c0"><b>Steuerung und Gameplay</b></span>

### **Steuerung:**

\- Automatisches Zielen und Schießen

### **UI / UX:**

\- Übersichtliches HUD mit Leben, XP, Waffenslots, der aktuellen Welle

### **Schwierigkeitsanpassung:**

\- Gegner skalieren mit der Spielzeit, damit es herausfordernd bleibt

\- Vor einem Spiel wählt der Spieler eine Map aus. Daraus ergibt sich der Schwierigkeitsgrad (Easy, Advanced und Hard). Je schwerer, desto mehr Gold bekommt man

### **Sterben / Wiederbeleben:**

\- Stirbt der Spieler im Singleplayer, ist das Spiel beendet

\- Stirbt der Spieler im Multiplayer, wird man am Ende der Welle wiederbelebt

### **Multiplayer:**

\- Multiplayer ist möglich <p style="text-decoration: underline; text-decoration-color: yellow;">(wenn global zu schwer, dann nur lokal über Hotspot etc.)</p>

\- Bis zu 4 Spieler

\- Verlässt ein Spieler das Spiel vor dem Endlosmodus, werden die Wellen wieder einfacher (angepasst an die aktuelle Spielerzahl), derjenige, der verlässt, bekommt kein Gold

\- Je mehr Spieler, desto mehr Gegner gibt es bzw. desto härter werden die Wellen

\- Läuft ein Spieler aus dem Bild, wird er als kleines Dreieck etc. am Rand des Bildschirms angezeigt. Der Bildschirm zoomt nicht raus

### **Maps:**

\- Maps werden nicht live generiert

\- Zu Beginn eines Spiels wählt man die Map aus und spielt auf ihr bis zum Ende

\- Maps unterscheiden sich durch das Theme, Hindernisse und Schwierigkeit