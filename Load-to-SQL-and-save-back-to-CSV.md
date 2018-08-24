There are many options to load CSV into PostgreSQL without knowledge of the table structure, or using script-generator.

## LOAD
Load the CSV

###  Using CSVkit
With previous [CSVkit](http://csvkit.rtfd.org/) installation you can use

```sh
wget -c https://raw.githubusercontent.com/datasets-br/state-codes/master/data/br-state-codes.csv
csvsql --db postgresql:///database --insert br-state-codes.csv
```  
###  Using pack2sql to FOREIGN TABLE

See code generator as [pack2sql](https://github.com/okfn-brasil/lexml-vocabulary/blob/master/src/pack2sql.php), it generates the `sh` and SQL scripts, something as 

```sh
wget -O /tmp/br_state_codes.csv -c https://raw.githubusercontent.com/datasets-br/state-codes/master/data/br-state-codes.csv
```

```sql
          CREATE EXTENSION file_fdw;
          CREATE SERVER files FOREIGN DATA WRAPPER file_fdw;

	  DROP FOREIGN TABLE IF EXISTS tmpcsv_br_state_codes CASCADE;
	  CREATE FOREIGN TABLE tmpcsv_br_state_codes (
		subdivision text,
		region text,
		name_prefix text,
		name text,
		id integer,
		"idIBGE" text,
		"wdId" text,
		"lexLabel" text,
		creation integer,
		extinction integer,
		category text,
		"timeZone" text,
		"utcOffset" integer,
		"utcOffset_DST" integer,
		"postalCode_ranges" text,
		notes text
	  ) SERVER files OPTIONS ( 
	     filename '/tmp/br_state_codes.csv', 
	     format 'csv', 
	     header 'true'
	  );
```

### Relative-path copy
After create a table from the header and inferred datatypes as a table `t`, 
```sh
psql -h remotehost -d remote_mydb -U myuser -c \
   "copy t from STDIN with delimiter as ','" < ./relative_path/file.csv
```

## SAVE
Exemplo, gravando via `psql` para `/tmp`:
```sql
COPY (select * from tmpcsv_br_state_codes) TO '/tmp/test_ibge.csv' CSV HEADER;
```