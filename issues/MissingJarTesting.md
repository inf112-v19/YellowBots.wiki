Date: 2019-07-02

## Hva skjedde
Etter flere merges med master ble det med tilfeldig brukertest oppdaget att programmet ikke kjørte dersom det ble startet fra en bygget JAR fil.

Etter litt feilsøking viste det seg at dette skyltes resurser som ble referert til med filsti, noe som ikke er mulig da JAR er én enkelt fil.

## Hvorfor skjedde dette
Dette har skjedd fordi at det ikke ble kjørt tilstrekkelig brukertest før "release"

## Hvordan ordnet vi problemet
Problemet ble oppdaget i god nok tid før frist, og en normal bugfix var heldigvis fortsatt mulig.

## Hvordan unngår vi dette i fremmtiden
Det må tydelig innarbeides et bedre regime for brukertest før release. For eksempel kan en sjekkliste fylles ut før release starter.