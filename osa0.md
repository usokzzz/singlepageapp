
# 0.5 Single Page App

```mermaid
sequenceDiagram
    participant Selain
    participant Palvelin

    Selain->>Palvelin: GET /spa
    Palvelin-->>Selain: HTML-sivu

    Selain->>Palvelin: GET /main.css
    Palvelin-->>Selain: CSS-tiedosto

    Selain->>Palvelin: GET /spa.js
    Palvelin-->>Selain: JavaScript-tiedosto

    Note right of Selain: JavaScript suoritetaan

    Selain->>Palvelin: GET /data.json
    Palvelin-->>Selain: Muistiinpanot JSON-muodossa

    Note right of Selain: Muistiinpanot näytetään selaimessa
```


## 0.6 Uusi muistiinpano SPA-versiossa

```mermaid
sequenceDiagram
    participant Selain
    participant Palvelin

    Note right of Selain: Käyttäjä kirjoittaa uuden muistiinpanon ja painaa Save-painiketta

    Note right of Selain: JavaScript käsittelee lomakkeen lähetyksen
    Note right of Selain: Uusi muistiinpano lisätään notes-listaan ja sivu päivitetään ilman uudelleenlatausta

    Selain->>Palvelin: POST /new_note_spa
    Note right of Selain: Lähetetään muistiinpano JSON-muodossa (content ja date)

    activate Palvelin
    Note right of Palvelin: Palvelin tallentaa uuden muistiinpanon

    Palvelin-->>Selain: HTTP 201 Created
    deactivate Palvelin

    Note right of Selain: Selain vastaanottaa vastauksen
    Note right of Selain: Käyttäjä näkee uuden muistiinpanon ilman sivun uudelleenlatausta
```
