---
title: "IncFontSize"
---

# IncFontSize

## Beschreibung

Vergrößert oder verkleinert die Schriftgröße.

```pascal
procedure IncFontSize(aReport: TppReport; const aIncrement: Integer);
```

## Parameter

| Parameter | Bedeutung |
| --- | --- |
| `aReport` | der Report, dessen Komponenten bearbeitet werden sollen |
| `aIncrement` | Wert, um den der Zeichensatz vergrößert (oder bei negativem Increment) verkleinert werden soll |

## Beispiel

```pascal
...procedure ReportOnStartFirstPass;
begin
  IncFontSize(Report,1);
end;
```

**Zurück zu [RAP-Funktionen](/reporting/rap)**
