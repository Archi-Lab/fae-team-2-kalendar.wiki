1.![Klassenmodell](https://github.com/Archi-Lab/fae-team-2-kalendar/wiki/resources/kalendermodel2.png)

### Building Blocks in Klassen umgesetzt:
* Kalender - @Entity
  * Name - @Embeddable (used as @Embedded)
  * Zeitzone - @Embeddable (used as @Embedded)
  * Kalendereintragsliste (@OneToMany)
  * DVP (@ManyToOne)
* Dementiell Veränderte Person - @Entity
  * Nachname - @Embeddable (used as @Embedded)
  * Vorname - @Embeddable (used as @Embedded)
* Kalendereintrage - @Entity
  * Beschreibung - @Embeddable (used as @Embedded)
  * Adresse - @Embeddable (used as @Embedded)
  * Datum - @Embeddable (used as @Embedded)
  * Titel - @Embeddable (used as @Embedded)

