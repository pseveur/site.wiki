Demande de Création/Modification d'une table DB2 suivie d'une sauvegarde

```plantuml format="svg"
hide footbox
actor Dev
box "Workstation"
participant IDEM
end box
box "Mainframe"
participant TZC as "Topaz\nConnect"
participant DBAS as "DBA\nServices" 
participant DBAB as "DBA\nBatch" 
end box

Dev -> IDEM: DoWork
activate IDEM
== Q01 ==
IDEM -> TZC : Q01
deactivate IDEM
activate TZC
TZC -> DBAS : Q01
activate DBAS

TZC <- DBAS : pseudo-DDL
destroy DBAS
IDEM <- TZC : pseudo-DDL
destroy TZC
activate IDEM
== Q02 ==
IDEM -> TZC : Q02 + pseudo-DDL
deactivate IDEM
activate TZC
TZC -> DBAS : Q02 + pseudo-DDL
activate DBAS

TZC <- DBAS : OK save
destroy DBAS
IDEM <- TZC : OK save
destroy TZC
activate IDEM
Dev <- IDEM: Done
destroy IDEM

```