# Coding Conventions

Um den Quellcode in einem einheitlichen Stil zu halten, ist die 
Festlegung einer "Coding Convention":http://de.wikipedia.org/wiki/Programmierstil 
(Programmierstil) von Nöten. Dies bedarf einer Diskussion und eines Konsens, 
aber um den Prozess zu beginnen hier ein paar Vorschläge, basierend auf K&R.

Um am einfachsten eine konsistente Formatierung vorzunehmen, kann Eclipse 
genutzt werden. Einfach K&R als bevorzugte Formatierungsvorlage in den 
Workspace-Settings auswählen, und dann die zu formatierenden Quellcodeteile
markieren (z.B. mit Strg+A ;-)) und mit Strg+Shift+F formatieren lassen (bzw 
im Kontextmenü den entsprechenden Menupunkt anwählen). *Bitte nur den eigenen 
oder offensichtlich falsch formatierten Code so behandeln.*


## Einhaltung

Ab dem Zeitpunkt, zu dem die Coding Conventions festgelegt werden, sind sie 
für alle verbindlich und es ist sich daran zu halten. Sollte man im Rahmen 
seiner Arbeit über Quelltext stoßen der gegen die Coding Conventions verstößt, 
so darf (kann/muß) dieser entsprechend angepaßt werden.


## Einrückung


Für die Einrückung von Code(!) werden Tabulatoren verwendet. Dies erlaubt es 
jedem, seinen Editor oder seine Entwicklungsumgebung auf die bevorzugte 
Tabulatorbreite zu stellen. Das heißt, falls Alice gerne ihren Code zwei 
Spalten eingerückt haben möchte, aber Bob 4 Spalten bevorzugt, so ist dies 
mit Tabulatoren überhaupt kein Problem. 

Für die Formatierung (Einrückung von Kommentaren, etc) werden ausschließlich 
Leerzeichen genutzt, da ein Einsatz von Tabulatoren hier die Formatierung 
zerstören könnte.

Beispiel (Tabulatoren sind mit <tab> gekennzeichnet, Leerzeichen sind 
Leerzeichen):

<pre>
int.main().{
<tab>// counter
<tab>int count = 0;
<tab>while (getSomeValue() == 0)
<tab><tab>count++;
<tab>if (getSomeOtherValue() == count || getYetAnotherValue() == -1
<tab>    || getYetAnotherValue() == 0)
<tab>{
<tab><tab>setSomeValue(count);    // here we set a value which will later do
<tab><tab>                        // something which is really a lot of fun
}
</pre>

Man beachte in der vorletzten Zeile, daß sie mit zwei Tabulatoren eingerückt
 ist um auf die aktuelle Codetiefe zu kommen, und anschließend Leerzeichen 
benutzt werden um den Kommentar an die korrekte Stelle zu platzieren. Einige 
Editoren haben manchmal den Drang, diese Leerzeichen auch in Tabulatoren zu 
verwandeln, hier also aufpassen. Aber Kommentare sollten im Regelfall sowieso 
ÜBER dem entsprechenden Code stehen.


## Leerraum


Oftmals vernachlässigt werden Leerzeichen und -zeilen. Sie tragen viel dazu 
bei, Quelltext lesbar zu machen. Für den Compiler ist es (theoretisch) kein 
Problem, wenn der gesamte Programmtext in einer einzigen Zeile daherkommt, 
allerdings sind wir Menschen dann nicht mehr in der Lage ihn zu verstehen.


### Leerzeichen

Analog zu "normalen" Texten sollte nach einem Komma stets ein Leerzeichen 
kommen. Das gleiche gilt für Schlüsselwörter wie if, for und while (dies sind
keine Funktionsaufrufe!), und auch für den Beginn von Kommentaren (also /* 
bzw. //). Bei Vergleichs- (==, !=, <, <=, >, >=) und Zuweisungsoperatoren (=, 
+=, -=, etc) kommt sowohl links als auch rechts ein Leerzeichen.


### Zeilenumbrüche

Analog zu Absätzen in Texten sollten Leerzeilen zwischen in sich abgeschlossene 
Aktionen eingefügt werden. Damit wird der Quelltext aufgelockert, das Auge 
kann sich besser und schneller orientieren. 

Es gilt auch die Regel: je Zeile nur eine Operation. Zum Beispiel sollte nach 
der if-Bedingung stets ein Zeilenumbruch erfolgen und der auszuführende Block 
erst in der nächsten Zeile beginnen (ditto bei else). 

Und nach Blöcken jedweder Art sowie vor Kommentaren bietet sich so gut wie 
immer eine Leerzeile an. 


###  Zeilenlänge


Zeilen sollten in der Regel 70-80 Zeichen nicht überschreiten. Es darf niemals
nötig sein, horizontal zu scrollen. 

Es gibt zwei häufige Gründe, wie es zu langen Zeilen kommt. Das ist zum einen 
eine große Einrückungstiefe (Verschachtelung), zum anderen lange Ketten von 
Bedingungen z.B. in einem if-Statement.

Sollten durch Verschachtelung große Einrückungstiefen entstehen und so der 
Quelltext immer weiter nach rechts rutschen, so ist dies oftmals ein Zeichen, 
daß etwas nicht in Ordnung ist. Projekte wie der Linux-Kernel stellen hier die 
Aussage auf: "if you need more than 3 levels of indentation, you're screwed 
anyway, and should fix your program" ("Quelle":http://git.kernel.org/?p=linux/kernel/git/torvalds/linux-2.6.git;a=blob_plain;f=Documentation/CodingStyle;hb=HEAD). 
Das muß man vielleicht nicht zu eng sehen, aber man sollte sich schon 
überlegen, ob bei großer Verschachtelung nicht ein anderes Design besser wäre 
(z.B. Auslagerung in andere Funktionen).

Ähnliches gilt, wenn in einem if-Statement soviele Bedingungen abgefragt 
werden, daß ein oder mehrere Zeilenumbrüche erforderlich werden. Schon aus 
optischen Gründen ist das unschön, hinzu kommt das solche umfangreichen 
Konstrukte in der Regel nicht auf einen Blick verständlich sind. Es wäre 
eventuell ratsam, die Bedingung (oder Teile hiervon) wo möglich als isXYZ() 
Funktion auszulagern. Das hält den Code übersichtlich und verbessert den 
Lesefluß. Damit aber nicht anschließend hunderte von isXYZ()-Funktionen den 
Quellcode unübersichtlich werden lassen, sollte dies nur dann geschehen wenn 
es wirklich Sinn macht und möglichst einen Ausdruck betrifft, welcher an 
mehreren Stellen abgefragt wird.


### Beispiel


Am folgenden Beispiel sollte man gut sehen, wie sich der Einsatz von 
Leerzeichen und Leerzeilen auswirkt. badSpacing() ist (für die meisten Leute) 
wesentlich schwerer zu lesen und zu durchblicken als goodSpacing(), da die 
Informationen dichter aneinander gedrängt sind. 

<pre>
void badSpacing(){
   if(getValue(1,7,1,4)==15){
      //ersten schritt ausführen
      bool result=callFunction(15,true);
      //falls Fehler, hier abbrechen
      if(result==false)return;
      //zweiten schritt ausführen
      result=callAnotherFunction();
   }
}

void goodSpacing() {

   if (getValue(1, 7, 1, 4) == 15) {

      // ersten schritt ausführen
      bool result = callFunction(15, true);

      // falls Fehler, hier abbrechen
      if (result == false)
         return;

      // zweiten schritt ausführen
      result = callAnotherFunction();
   }
}
</pre>


## Variablen- und Funktionsnamen


Variablen werden wie folgt geschrieben:
* Makros (#define) komplett in Großbuchstaben
* Konstanten in "CamelCase":http://en.wikipedia.org/wiki/CamelCase mit großem Anfangsbuchstaben
* Klassennamen und structs in "CamelCase":http://en.wikipedia.org/wiki/CamelCase mit großem Anfangsbuchstaben 
* sonstige Variablen und Funktionsnamen in "CamelCase":http://en.wikipedia.org/wiki/CamelCase mit kleinem Anfangsbuchstaben

Variablen- und Funktionsnamen sollten so kurz wie möglich, aber so lang wie 
nötig sein. Je größer der "Scope":http://en.wikipedia.org/wiki/Scope_(programming), 
desto aussagekräftiger sollte der Name sein. Zugunsten der Lesbarkeit sollte 
auf ungewohnte oder übertriebene Abkürzungen verzichtet werden. Namen mit 3 
oder weniger Buchstaben sind regelmäßig nur für temporäre/kurzlebige Variablen 
einzusetzen. 


## Kommentare


* Jede Funktion und Klassenvariable muß mit Doxygen-Kommentaren versehen werden.
* Bei Funktionen müssen Parameter und Rückgabewert dokumentiert sein.
* Kommentare sind in halbwegs korrektem Englisch zu verfassen, ansonsten in Deutsch


## Datei- und Funktionsgröße


Funktionen sollten nach Möglichkeit 1-2 Bildschirmseiten nicht überschreiten.

Dateien sollten nach Möglichkeit nur eine Zeilenanzahl im zwei- bis 
dreistelligen Bereich haben.


## Optik


Die bisher aufgeführten Konventionen sollten schon ausreichen, um den Code 
einheitlich und lesbar zu halten. Darüber hinaus gibt es aber weitere 
Möglichkeiten, den Quellcode "hübsch" zu gestalten.

Eine Möglichkeit ist der Einsatz vertikaler Ausrichtungen von Textzeilen oder 
z.B. Gleichheitszeichen. Auch bei Doxygen-Funktionskommentaren kann eine 
bessere Formatierung die Lesbarkeit erhöhen. Da man z.B. die @param-Werte in 
gedruckten Texten dreispaltig formatieren würde, bietet es sich an, dies auch 
im Quellcode so zu machen.

<pre>
 /**
** Suboptimal formatting
  *
** @param motorPosition the position of the motor to set
** @param motor the motor for which to set the position
** @return true iff setting the position was successful, false otherwise
 */
  void test() {
    uint32_t counter = 0;
    bool success = false;
    char bufferr18;
    int16_t bufferUsed = 0;

    // ...
  }

 /**
  ** Same code but easier to read
  **
  ** @param  motorPosition   the position of the motor to set
  ** @param  motor           the motor for which to set the position
  **
  ** @return true iff setting the position was successful, false otherwise
  */

  void test() {
    uint32_t counter     = 0;
    bool     success     = false;
    char     bufferr18;
    int16_t  bufferUsed  = 0;

    // ...
  }
</pre>

Auch bei Bedingungen kann durch ansprechende Formatierung die Lesbarkeit 
erhöht werden:

<pre>
  if (Role::currentRole == R_Attacker && server.whoHasBehavior(B_Dribble) > 0 && (Behavior::currentBehavior != B_Dribble
      || robotID > server.getID(server.whoHasBehavior(B_Dribble))))
  {
    // ..
  }

versus

  if (    Role::currentRole == R_Attacker
       && server.whoHasBehavior(B_Dribble) > 0
       && (    Behavior::currentBehavior != B_Dribble
            || robotID > server.getID(server.whoHasBehavior(B_Dribble))
          )
     )
  {
    // ..
  }
</pre>


## Includes

Nach Möglichkeiten sollten so wenig #include-Anweisungen wie möglich in Header-
Dateien stehen, sondern nach Möglichkeit lieber in den entsprechenden cpp-
Dateien aufgeführt werden. Aber auch da gilt: #include-Anweisungen die nicht 
benötigt werden sollten entfernt werden.


## Literatur


** "Code Complete 2nd edition":http://en.wikipedia.org/wiki/Code_Complete