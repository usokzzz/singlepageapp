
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
