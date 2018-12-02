## Kalender REST API v01

[Änderungsentscheidungen im Decisionlog](https://github.com/Archi-Lab/fae-team-2/wiki/Decision-Log#2-iteration-rest-api)

### Hypermedia Status Diagramm (Kalender)

![REST_kalender_v01](https://github.com/Archi-Lab/fae-team-2-kalendar/wiki/resources/REST_kalender_v01.png)

### REST API Method Call Tabelle

| Method | URI                                    | Action                                         |
|--------|----------------------------------------|------------------------------------------------|
| POST   | /k                                     | Lege einen Kalender an                         |
| GET    | /k/{k-id}                              | Rufe Kalender 'k-id' ab                        |
| PUT    | /k/{k-id}                              | Aktualisiere Kalender 'k-id'                   |
| DELETE | /k/{k-id}                              | Entferne Kalender 'k-id' aus Datenbank         |
| POST   | /ke                                    | Lege einen Kalendereintrag an                  |
| GET    | /ke/{ke-id}                            | Rufe Kalendereintrag 'ke-id' ab                |
| PUT    | /ke/{ke-id}                            | Aktualisiere Kalendereintrag 'ke-id'           |
| DELETE | /ke/{ke-id}                            | Entferne Kalendereintrag 'ke-id' aus Datenbank |
