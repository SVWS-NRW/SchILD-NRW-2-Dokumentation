---
title: "LernfelderZuFachklasse"
---

# LernfelderZuFachklasse

## Beschreibung

Gibt die Lernfelder einer Fachklasse aus

```pascal
function LernfelderZuFachklasse( fachklasse_id: integer): string;
```

## Parameter

| Parameter | Bedeutung |
| --- | --- |
| `fachklasse_id` | Die Fachklasse_ID des Schülers (aus Stammdaten oder Lernabschnittsdaten) |

## Rückgabewert

Lernfelder im Richtext.

## Beispiel

```pascal
procedure DetailBeforePrint;
 begin
  RichText_LF.RichText := LernfelderZuFachklasse( Schueler[ 'Fachklasse_ID'] );
End;
```

**Zurück zu [RAP-Funktionen](/reporting/rap)**
