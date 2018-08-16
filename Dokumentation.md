# fbGraph
Facebook-Graph Informationen für moziloCMS

## Funktionalität
Das fbGraph Plugin liest den Facebook-Graphen einer Facebookseite aus und gibt gewünschte Informationen zurück, wie beispielsweise die aktuelle Anzahl an Likes oder die Seitenbeschreibung.  
Wer seinen Facebook-Graphen anschauen möchten, braucht nur seine Facebookseite aufrufen und das www in der URL durch das Wort graph ersetzen. Der Graph von Facebook selbst ist z.B. dieser: http://graph.facebook.com/facebook

**Achtung**: Seit dem 30.04.2015 hat Facebook seine Graph API von Version 1.0 auf 2.0 aktualisiert, sodass ein unautorisierter Zugriff auf die Graph Informationen nicht mehr möglich und dieses Plugin nicht mehr funktionsfähig ist.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das fbGraph Plugin notwendig:
- moziloCMS ab Version 2.0

## Download
[fbGraph-master.zip](https://github.com/devmount-mozilo/fbGraph/archive/master.zip) [~23 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte fbGraph Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner fbGraph in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte fbGraph Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {fbGraph|<id>|<tag>|<after>}

Gibt die fbGraph Informationen zurück.

1. Parameter `<id>`:
Die Facebook-ID der gewünschten Facebookseite. Das kann sowohl die numerische ID, als auch der Seitenname sein. Wer die Facebook-ID seiner Seite nicht genau kennt, ruft diese Seite auf und notiert hier den Namen, der hinter `www.facebook.com/` steht.
2. Parameter `<tag>`:
Hier wird nun die gewünschte Information ausgewählt. Mögliche Werte sind:
    - `about`
    - `category`
    - `company_overview`
    - `founded`
    - `description`
    - `is_published`
    - `talking_about_count`
    - `username`
    - `website`
    - `were_here_count`
    - `id`
    - `name`
    - `link`
    - `likes`
**Achtung**: Ich empfehle vor dem Setzen dieses Parameters das Überprüfen des eigenen Graphen, ob der entsprechende Wert auftaucht. Es stehen nicht alle Informationen in jedem Graph, sondern immer nur die Relevanten.
3. Parameter `<after>`:
Hier kann Text notiert werden, welcher nach der entsprechenden Information angehängt werden soll (hat man z.B. die Option `likes` gewählt, könnte hier etwas wie "gefällt das." stehen.

## Administratoreinstellungen
Für dieses Plugin sind keine Administratoreinstellungen verfügbar.

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>