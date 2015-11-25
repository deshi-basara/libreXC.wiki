Hier soll die Kommunikationsspezifikation für die Kommunikation zwischen Arduino und Linuino festgehalten werden.
Ich habe mal ein paar Befehle aufgelistet, das soll aber eher Beispielcharakter haben.

###  Beispiel

**befehlsname ( _argument1,argument2_ )** - Beschreibung des Befehls

# Befehle Arduino -> Linuino

****




# Befehle Linuino -> Arduino

**reset_OBD()** - OBD2UART-Controller reset

**get_VIN()** - VIN des Fahrzeugs auslesen

**get_PID(** _pid_id_ **)** - spezifizierte PID auslesen

**get_Protocol()** - verwendetes Diagnoseprotokoll auslesen

**get_voltage()** - Bordspannung auslesen

