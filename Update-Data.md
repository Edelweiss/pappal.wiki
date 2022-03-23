# HGV Aquila

Datenfelder Titel (Originaltitel bei HGV), Keywords (Inhalt bei HGV), Provenance (Ort bei HGV), dateHgvFormat (Datierung bei HGV), DigitalImages (Ausgelagerte Tabelle pictureLink bei HGV) updaten.

* title (inhalt)
* keywords (originaltitel)
* provenance (ort)
* dateHgvFormat (datierung)
* digitalImages (url)

Vielleicht auch:

* ddb
* collection
* volume
* century
* year
* month
* day
* material 

## Test

```sql
SELECT
  s.id,
  s.hgv,
  s.ddb,
  s.title, h.originaltitel,
  s.keywords, h.inhalt,
  s.provenance, h.ort,
  s.dateHgvFormat, h.datierung,
  s.digitalImages, p.url
FROM
  sample s JOIN hgv.hgv h ON s.hgv = h.id LEFT JOIN (SELECT hgv_id, GROUP_CONCAT(url SEPARATOR ', ') AS url FROM hgv.pictureLink GROUP BY hgv_id ) as p ON p.hgv_id = h.id
WHERE
  s.hgv IN (80124, 2111)
```

## Ausführung

```sql
UPDATE
  sample s JOIN hgv.hgv h ON s.hgv = h.id LEFT JOIN (SELECT hgv_id, GROUP_CONCAT(url SEPARATOR ', ') AS url FROM hgv.pictureLink GROUP BY hgv_id ) as p ON p.hgv_id = h.id
SET 
  s.title = h.originaltitel,
  s.keywords = h.inhalt,
  s.provenance = h.ort,
  s.dateHgvFormat = h.datierung,
  s.digitalImages = p.url
WHERE
  s.hgv IN (80124, 2111)
```

# HGV EpiDoc

Daten, die so nicht in HGV Aquila zu finden sind

* dateWhen
* dateNotBefore
* dateNotAfter
* dateSort