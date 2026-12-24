---
title: "ShortDayNames"
---

# ShortDayNames

## Beschreibung

Gibt den abgekürzten Namen eines Wochentags zurück. Die übergebene Zahl bestimmt den Wochentag.

```pascal
function ShortDayNames(aTag: Integer): String;
```

## Parameter

| Parameter | Bedeutung |
| --- | --- |
| `aTag` | Nr. des Wochentages (1=Sonntag,..., 7=Samstag) |

## Rückgabewert

Kurzname des Wochentages

## Beispiel

```pascal
Label27.Caption:=ShortDayNames(1); (*Son*)
```

**Zurück zu [RAP-Funktionen](/reporting/rap)**
