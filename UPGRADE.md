# Upgrade-Dokumentation zur Verbesserung der EXT:supi-Integration

## Notizen

- 04.05.: <https://docs.google.com/document/d/1of7EIaGKWb9n5q7JOSUxMoF9NDSfb6w_bz0SY4VOFrw/edit?tab=t.z3evowllxmox>
- 07.05.: <https://docs.google.com/document/d/1ghHv_g9IhRJbF2b1lZ5R-W1_hcg1htBRvZrODkPQxQ0/edit?tab=t.moiiwc3rgu5i>

## 1. Integration der Services als FAL-File-Typen

Alle Services sollen als FAL-File-Typen integriert werden. Dafür werden ein `$serviceHelper` sowie ein `$serviceRenderer` benötigt.

Wir haben uns darauf verständigt, für jeden Service, der aktuell im Einsatz ist, einen eigenen File-Typ zu definieren.

Folgende Services sollen berücksichtigt werden:

- Google Maps
- Podigee
- Meta (Instagram/Facebook)
- Analytics
- Tag Manager
- Matomo
- Spotify
- YouTube
- Vimeo

In diesen File-Typen soll künftig nur noch die jeweilige URL beziehungsweise ID hinterlegt werden, beispielsweise bei Analytics, Matomo oder dem Google Tag Manager.

Ob die Ablage von IDs an dieser Stelle sinnvoll ist, muss noch genauer geprüft werden. Aktuell werden diese Werte aufgrund unterschiedlicher Hosts über die `.env`-Datei konfiguriert.

## 2. TypoScript-Optimierungen

Das TypoScript beziehungsweise die Integration der Services soll klarer und einfacher nachvollziehbar werden.

Aktuell ist nicht immer eindeutig ersichtlich, wie einzelne Services eingebunden werden müssen. Ziel ist es, die Konfiguration so zu strukturieren, dass die Integration transparenter, wartbarer und weniger fehleranfällig wird.

## 3. PHP-Codebasis

Im Zuge der Anpassungen sollte auch die PHP-Codebasis aufgeräumt und vereinheitlicht werden.

Wünschenswert wäre außerdem der Einsatz zusätzlicher Events an geeigneten Stellen, ähnlich wie bereits im TypeScript-Bereich. Dadurch könnten Erweiterungen oder projektspezifische Anpassungen flexibler umgesetzt werden.

