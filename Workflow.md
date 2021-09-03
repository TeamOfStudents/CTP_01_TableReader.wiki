# Workflow

## Übersicht
Zur Koordination der Arbeit an diesem gemeinsamen Projekt wird die Arbeit in viele kleine Arbeitspakete aufgeteilt. Die Arbeitspakete sind zu Übungszwecken erheblich kleiner als bei realen Softwareprojekten zu erwarten wäre, da die Teamarbeit der Hauptzweck des Projektes ist und nicht die schnellstmögliche oder effiziente Umsetzung des Projekts.


### Issues

Die einzelnen Arbeitspakete werden in der Planungsphase mit Hilfe von GitHub:issues organisiert. Bei der Abarbeitung eines Arbeitspakets sollte darauf geachtet werden, dass die gegebene Aufgabe so präzise wie möglich umgesetzt wird und der gestellte Aufgabenrahmen nicht überschritten wird, um nicht Aufgaben eines anderen Arbeitspakets gleich mit zu erledigen.

### GitHub Flow

Der [GitHub Flow](https://guides.github.com/introduction/flow/) beschreibt den Grundgedanken von Git/GitHub, dass Arbeiten und Änderungen nie direkt auf dem `main` Branch erfolgen sollten. Diesem Grundgedanken möchte ich hier folgen, die genauen Arbeitsschritte sind unter "detaillierte Vorgehensweise" beschrieben.

### Pull Requests
Im Normalfall hat niemand direkte Schreibberechtigung auf dem `main` Branch, es muss zwingend ein pull request erstellt werden, dieser muss von 2 Personen reviewed werden (Die Anzahl von 2 Personen ist dabei erstmal willkürlich gewählt und hängt von der Anzahl der Personen ab die sich aktiv am Projekt beteiligen).


## Detaillierte Vorgehensweise
Diese Vorgehensweise ist eine Empfehlung und "Work in Progress", sie kann als Checkliste zum abarbeiten von Issues / Arbeitsaufträgen genutzt werden.

### Abarbeiten von Arbeitspaketen

- Auswahl des Arbeitspakets  <details><summary>`klicken für mehr Infos:`</summary>
Eine Auflistung der zur Bearbeitung zur Verfügung stehenden Arbeitspakete / Issues findet sich z.B.<br> im [Project Board "Planung" unter ToDo](https://github.com/ComcaveTeamwork/CTP_01_TableReader/projects/2#column-15641992) 
oder<br> in einer [gefilterten Issue Liste](https://github.com/ComcaveTeamwork/CTP_01_TableReader/issues?q=is%3Aissue+is%3Aopen+-label%3A%22--+in+Bearbeitung%22%2C%2B%2Bdependent%2B%2B)
</details>

- in dem Issue zum Arbeitspaket einen Kommentar hinterlassen, dass Ihr das Issue/Arbeitspaket gerne bearbeiten wollt. Wenn Euch das Issue dann zugewiesen wurde, weiter zum nächsten Schritt. <details><summary>`klicken für mehr Infos:` Thema Assignees</summary>
Bezüglich der Zuweisung von issues und pull requests wartet bitte bis Euch issues/PRs zugewiesen werden. Es ist hier technisch möglich dass Ihr Euch selbst zuweist, vermeidet dieses bitte bzw. macht das nur nach Absprache.
</details>


- Dem Issue das Label "In Bearbeitung" hinzufügen, siehe auch [GitHub Hilfe zu Labels](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels#applying-a-label)

- Einen neuen Branch erstellen, Namenskonvention: `<author>-<branch-type>-<issue#>-<summary>` <details><summary>`klicken für mehr Infos:`</summary>
_branch-type_ ist hier im Normalfall (für die Abarbeitung von Arbeitspaketen) "**feature**", weitere Möglichkeiten wären z.B. "**bug**" oder "**testing**" <br>
Alle Arbeiten am Code geschehen zunächst auf diesem neuen `feature` Branch ("feature" weil hier neue Features entwickelt werden). Der Branch sollte vorzugsweise innerhalb dieses Repositories erstellt werden, nicht in einem Fork - zwecks Übersichtlichkeit und Automatisierung). Der Name des Branches sollte sich an folgendem Schema orientieren:<br> `<author>-<branch-type>-<issue#>-<summary>`, also z.B. <br> `HolgerSin-feature-11-button_einfuegen`. <br> Hierbei sollte _summary_ ein kurzes und prägnantes Stichwort sein, kein langer Text.
</details>

- Einen [**Draft** Pull Request](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests#draft-pull-requests) stellen, dabei den bearbeiteten [Issue verlinken](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue),  
Namenskonvention `"PR for issue #"-<issue#>-<summary>` <details><summary>`klicken für mehr Infos:`</summary> 
Der Pull Request dient dazu, den neu geschaffene (`feature`) Branch später auf den `main` Branch zu mergen. Die Bezeichnung **Draft** bedeutet, dass der Pull Request und die Arbeiten am Code noch im Anfangsstadium und nicht "ready for review" sind. Der Draft Pull Request sollte bitte so früh wie möglich gestellt werden. Dadurch wird für jedermann in der Projektübersicht deutlich, dass die Arbeit tatsächlich begonnen hat. <br>
Tragt Euch selbst dann am besten auch als Assignee ein. <br>
Folgendes geschieht bei der Erstellung eines Pull Requests automatisch: Der Pull Request erhält ein Label "++Draft PR++" und er wird zum Project Board hinzugefügt (ggf. auch zu mehreren)
</details>

- Code bearbeiten und auf den `feature` Branch comitten. Dabei die gegebene Aufgabe so präzise wie möglich umsetzen und den gestellten Aufgabenrahmen nicht überschreiten.

- Wenn der bearbeitete Branch bereit zum Review ist, [den Pull Request als "ready for review" markieren](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review)

- Andere Teammitglieder zum Review markieren - Stand 03.09.21: 4 Reviewer required, am besten alle (aktiven) Teammitglieder zum Review markieren

### Teilnahme am Review process

Damit der Gesamtprozess funktioniert, ist es nötig sich auch am Reviewprozess zu beteiligen. Der Reviewprozess dient im produktiven Einsatz insbesondere der Sicherstellung der Qualität des Codes, in unserem Repository wäre es auch eine gute Möglichkeit, die Grundkenntnisse in Javascript zu festigen indem man die Pull Requests der Kollegen reviewt.
Wenn Ihr zum Review eingeladen wurdet, wäre es Begrüßenswert wenn Ihr nach Ansicht der im Code vorgenommenen Änderungen einen Review hinterlasst. Ein Review kann 3 Zustände haben:
- Approving
- Comment only
- Changes requested

[Weitere Infos zum Reviewprozess bei GitHub](https://docs.github.com/en/github/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews)