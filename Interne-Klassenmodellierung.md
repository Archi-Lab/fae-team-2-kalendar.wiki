# Interne Klassenmodellierung
## Kalender:
* Einem Kalender ist genau eine DVP zugeordnet.
* Es kann ein Kalender für n Kalendereinträge existieren. 
* Alle AsIs, die der DVP zugeordnet sind können die Kalender einsehen.
* Der AsI mit der Rolle "Hauptverantwortlicher" darf die Kalender bearbeiten.

## Kalendereintrag:
* Es können n Kalendereinträge für einen Kalender existieren.
* Einem Kalendereintrag sind beliebig viele DVPs zugeordnet.
* Einem Kalendereintrag ist mindestens eine AsI mit der Berechtigung den Kalender zu bearbeiten zugeordnet.