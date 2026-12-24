---
title: "AnzahlElemente"
---

# AnzahlElemente

## Beschreibung

Liefert die Anzahl der durch das Trennzeichen getrennten Einzelelemente in "text"

```pascal
function AnzahlElemente( const text, trennzeichen: string ): integer;
```

## Parameter

| Parameter | Bedeutung |
| --- | --- |
| `text` | der zu analysierende Text |
| `trennzeichen` | Das Trennzeichen |

## Rückgabewert

Integerwert der Elementanzahl.

## Beispiel

```pascal
txt := '1,2,3,4':
if AnzahlElemente( txt, ',' ) > 2 then
```

**Zurück zu [RAP-Funktionen](/reporting/rap)**
