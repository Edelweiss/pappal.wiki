```sql
UPDATE
  sample s JOIN hgv.hgv h on s.hgv = h.id
SET 
  s.title = h.inhalt,
  s.keywords = h.originaltitel,
  s.provenance = h.ort,
  s.dateHgvFormat = h.datierung
WHERE
  s.tm = '80124'
```