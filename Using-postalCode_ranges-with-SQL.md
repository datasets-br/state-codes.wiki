
Normalize and convert `postalCode_ranges` to integer-ranges:

```sql
CREATE or replace FUNCTION csvranges_to_int4ranges(
  p_range text
) RETURNS int4range[] AS $f$
   SELECT ('{'|| 
      regexp_replace( translate($1,' -',',') , '\[(\d+),(\d+)\]', '"[\1,\2]"', 'g') 
   || '}')::int4range[];
$f$ LANGUAGE SQL IMMUTABLE;

CREATE or replace FUNCTION int4ranges_to_csvranges(
  p_range int4range[]
) RETURNS text AS $f$
   SELECT translate($1::text,',{}"',' ');
$f$ LANGUAGE SQL IMMUTABLE;

CREATE VIEW vw_state_codes AS 
  SELECT *, csvranges_to_int4ranges(postalcode_ranges) as postalcode_intranges 
  FROM tmpcsv_br_state_codes
;

CREATE or replace FUNCTION row_of_cep(p_cep int4) RETURNS tmpcsv_br_state_codes AS $f$
   SELECT subdivision,name_prefix,name,id,idIBGE,wdId,lexLabel,creation,extinction,
          category,timeZone,utcOffset,utcOffset_DST,postalCode_ranges,notes  
   FROM (
     SELECT *, unnest(postalcode_intranges) as r FROM vw_state_codes
   ) t WHERE $1 <@ r
$f$ LANGUAGE SQL IMMUTABLE;
```
Checking state of the CEP 04569-010: `SELECT subdivision FROM row_of_cep(04569010)`
... For a better solution see https://stackoverflow.com/q/46777151/287948
