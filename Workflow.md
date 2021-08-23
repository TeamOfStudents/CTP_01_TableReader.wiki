# Workflow

## Übersicht
Zur Koordination der Arbeit an diesem gemeinsamen Projekt wird die Arbeit in viele kleine Arbeitspakete aufgeteilt. Die Arbeitspakete sind zu Übungszwecken erheblich kleiner als bei realen Softwareprojekten zu erwarten wäre, da die Teamarbeit der Hauptzweck des Projektes ist und nicht die schnellstmögliche oder effiziente Umsetzung des Projekts.

### issues

Die einzelnen Arbeitspakete werden in der Planungsphase mit Hilfe von GitHub:issues organisiert. Bei der Abarbeitung eines Arbeitspakets sollte darauf geachtet werden, dass die gegebene Aufgabe so präzise wie möglich umgesetzt wird und der gestellte Aufgabenrahmen nicht überschritten wird, um nicht Aufgaben eines anderen Arbeitspakets gleich mit zu erledigen.

### pull requests
Im Normalfall hat niemand direkte Schreibberechtigung auf dem Main Branch, es muss zwingend ein pull request erstellt werden, dieser muss von 2 Personen reviewed werden (Die Anzahl von 2 Personen ist dabei erstmal willkürlich gewählt und hängt von der Anzahl der Personen ab die sich aktiv am Projekt beteiligen).

## Detaillierte Vorgehensweise
Diese Vorgehensweise ist eine Empfehlung und "Work in Progress", sie kann als Checkliste zum abarbeiten von Issues / Arbeitsaufträgen genutzt werden.

- Auswahl des Arbeitspakets  <details><summary>`klicken für mehr Infos:`</summary>
Eine Auflistung der zur Bearbeitung zur Verfügung stehenden Arbeitspakete / Issues findet sich z.B.<br> im [Project Board "Planung" unter ToDo](https://github.com/ComcaveTeamwork/CTP_01_TableReader/projects/2#column-15641992) 
oder<br> in einer [gefilterten Issue Liste](https://github.com/ComcaveTeamwork/CTP_01_TableReader/issues?q=is%3Aissue+is%3Aopen+-label%3A%22--+in+Bearbeitung%22%2C%2B%2Bdependent%2B%2B)
</details>

- Dem Issue das Label "In Bearbeitung" hinzufügen [GitHub Hilfe zu Labels](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels#applying-a-label)
- Einen neuen Branch erstellen <details><summary>`klicken für mehr Infos:`</summary>
Der Branch sollte vorzugsweise innerhalb dieses Repositories erstellt werden, nicht in einem Fork - zwecks Übersichtlichkeit und Automatisierung). Name des Branches sollte sich an folgendem Schema orientieren:<br> _Benutzername_-issue-_issueNumber_-_Stichwort_, also z.B. `HolgerSin-issue-11-button_einfuegen`. Hierbei sollte "Stichwort" ein kurzer und prägnanter Begriff sein, kein langer Text.
</details>
- Einen [Pull Request **Draft**](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests#draft-pull-requests) stellen, mit dem der neu geschaffene Branch auf den `main` Branch gemergt wird. Dieser Draft Pull Request sollte bitte so früh wie möglich gestellt werden
