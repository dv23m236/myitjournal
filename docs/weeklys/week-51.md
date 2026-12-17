# Woche 51 | 2026

---

### 📊 Wochenrückblick {#wochenrueckblick}
* **Abbau Weihnachtsfest**
* **ZMK AccessPoints Umschalten**
* **ZMK AccessPoints Fehlersuche**
* **Umschaltung ZMK**
* **Glasfaser reinigen**

Am Montagmorgen war ich mit Simon im vonRoll und wir haben die Weihnachtsdeko aufgeräumt. Nach einigen Unklarheiten in der Kommunikation konnten wir das erfolgreich erledigen. Den Rest des Tages habe ich mich auf die Umschaltung am Donnerstag vorbereitet. Am Dienstagmorgen ging ich direkt in die ZMK, um die Access Points auf den neuen Switch umzuschalten. Das hat grösstenteils gut funktioniert, allerdings gab es eine Hürde: Der Access Point auf Port 4 des neuen Switches kam nicht hoch. Da Hämpu nicht vor Ort war, habe ich das telefonisch mit ihm abgeklärt. Wir entschieden, dass ich diesen Access Point vorerst auslasse und mit der Umschaltung weitermache. Nachdem die restliche Umschaltung erfolgreich abgeschlossen war, ging ich zurück und wir haben uns das Problem gemeinsam angeschaut. Am Nachmittag gingen wir nochmals in die ZMK. Da Hämpu zuerst noch etwas anderes erledigen musste, begann ich alleine mit der Fehlersuche. Ich habe den Access Point gesucht, ihn mitgenommen und direkt am Switch eingesteckt. Dort funktionierte er, also lag das Problem nicht am Access Point selbst. Als Hämpu dazukam, stellten wir fest, dass der Access Point am alten Switch nur mit 100 Mbit/s lief. Das bedeutet, dass wahrscheinlich die Verkabelung hinter dieser Verbindung beschädigt ist. Da der neue Switch nicht auf 100 Mbit/s heruntergehen kann, konnten wir das Problem nicht selbst beheben und müssen nun warten, bis die Verbindung repariert wird. Am Mittwoch war der letzte Schultag in diesem Jahr. Wir hatten noch eine letzte Präsentation, die gut lief, und erhielten dafür die Note 5.6. Am Donnerstag gingen wir um 06:45 Uhr in die ZMK und ich startete die Umschaltung, während Hämpu mit Ramon beschäftigt war. Nach der Umschaltung habe ich alles dokumentiert, den Uplink verfolgt, ausgesteckt und dies ebenfalls dokumentiert. Danach blieb ich noch in der ZMK, schrieb mein Weekly und dokumentierte die verwendeten Befehle, damit ich sie nach den Ferien schnell wiederfinde. Am Nachmittag habe ich noch einige Switches zurückgesetzt und die Glasfaserkabel gereinigt.

---

### ⚠️ Probleme & Hilfestellungen {#probleme}

#### Aufgetretene Probleme
* **AccessPoint funktionierte nicht**: AccessPoint hatte kein PoE.

#### Benötigte Hilfestellungen
* **Verkabelung defekt**: Nach Troubleshooting fanden wir heraus dass das Kabel hinter dem Port wahrscheinlich defekt war, somit musste dies in Auftrag gegeben werden.

---

### 🧠 Reflextion {#reflexion}
Diese Woche konnte ich zum ersten Mal einen grossen Teil der Umschaltung in der ZMK selbstständig durchführen. Das hat mir gezeigt, dass sich meine Vorbereitung am Montag gelohnt hat. Sowohl am Dienstag als auch am Donnerstag lief die Umschaltung grösstenteils reibungslos, und ich habe danach alles sauber dokumentiert. Besonders gut fand ich, dass ich bei dem Access Point, der nicht hochkam, nicht einfach stehen geblieben bin. Ich habe mich zuerst mit Hämpu abgesprochen, die restliche Umschaltung fertiggestellt und am Nachmittag selbstständig mit der Fehlersuche begonnen. Auch die letzte Präsentation in der Schule lief gut, und mit der Note 5.6 bin ich sehr zufrieden. Am Montag gab es beim Aufräumen der Weihnachtsdeko einige Unklarheiten in der Kommunikation. Wenn ich solche Werte vor einer Umschaltung kontrolliere, kann ich Probleme schon im Voraus erkennen und einplanen. Bei der Fehlersuche habe ich gelernt, wie wichtig es ist, ein Problem Schritt für Schritt einzugrenzen. Indem ich den Access Point direkt am Switch getestet habe, konnte ich ausschliessen, dass das Gerät selbst defekt ist. Ausserdem habe ich verstanden, dass der neue Switch keine 100 Mbit/s mehr unterstützt und eine beschädigte Leitung deshalb plötzlich zum Problem werden kann. Für mich war es auch hilfreich, die verwendeten Befehle für mich zu dokumentieren. So kann ich nach den Ferien direkt daran anknüpfen und den ZMK-Lifecycle weiter selbstständig vorantreiben.

---

### 📅 Wochenausblick {#wochenausblick}
* **Ferien**

---

### 📎 Varia {#varia}
* **PkOrg**
