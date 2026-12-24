---
title: "ResetFaechervorbelegung"
---

# ResetFaechervorbelegung

## Beschreibung

Setzt interne Abfragen zurück, muss immer nach Verwendung von Faechervorbelegen oder
CreateNotenHeader aufgerufen werden.

```pascal
procedure ResetFaechervorbelegung;
```

## Beispiel

```pascal
Procedure ReportBeforePrint;
 begin
   Faechervorbelegen;
 end;

 Procedure ReportAfterPrint;
 begin
   ResetFaechervorbelegung;
 end;
```

**Zurück zu [RAP-Funktionen](/reporting/rap)**
