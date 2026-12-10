# Release notes

Overzicht van wijzigingen per versie van de Document Verzoek-plugin.

## 1.0.0

Vereist Valtimo 13.58.0 of hoger. De plugin is bijgewerkt naar Spring Boot 4 en Jackson 3 en werkt daardoor niet
meer met eerdere Valtimo-versies.

## 0.9.9

Ondersteuning voor Valtimo 13.48.0.

## 0.9.8

Added frontend documentation.

## 0.9.7

Valtimo bijgewerkt naar versie 13.44.0.
Events worden nu naar alle processen verzonden. Inclusief de processen in de bouwblokken gestart door de zaak.
3 voorbeelden van afhandelen:
- Rechtstreeks in het hoofdproces
- In een door de case gestart bouwblok
- Vanuit een message start event

## 0.9.5

Valtimo bijgewerkt naar versie 13.43.0.
Documentatie toegevoegd.
Set upload process for case bezwaar.

## 0.9.4

Valtimo bijgewerkt naar versie 13.41.0.

## 0.9.3
Verbeterde verwerking van documenten die buiten de eigen applicatie aan een zaak worden toegevoegd, met fijnmazigere abonnementfilters en duidelijkere logging.

## 0.9.2
Ondersteuning voor dynamische informatieobjecttypen bij het koppelen van documenten aan een zaak.

## 0.9.1
Toelichting en omschrijvingen toegevoegd voor de applicatie-ID-configuratie van de plugin.

## 0.9.0
Eerste release: documentgebeurtenissen uit Open Notificaties verwerken en doorgeven aan een lopend zaakproces.
