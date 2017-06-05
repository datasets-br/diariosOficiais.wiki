Populando

```sql

CREATE OR REPLACE FUNCTION reset_idseq(tablename text) RETURNS pg_catalog.void AS 
    $body$  
      BEGIN 
      EXECUTE
      'SELECT setval(pg_get_serial_sequence('''
         || $1 
         ||''', ''id''), coalesce(max(id),0) + 1, false) FROM '|| $1;
      END;  
$body$  LANGUAGE 'plpgsql';

DROP TABLE categorias_tmp;
CREATE TABLE categorias_tmp (
  secaoDoc text,
  secretaria text,
  departamento text,
  divisao text,
  secao text
);
COPY categorias_tmp FROM '/tmp/cateorias.csv' CSV HEADER;


DROP SCHEMA oficial CASCADE;
CREATE SCHEMA oficial;

CREATE FUNCTION oficial.limpa1(text, boolean DEFAULT true) -- falta normalizar para Iniciais maiusculas
RETURNS text AS $$
   SELECT trim(regexp_replace( CASE WHEN $2 THEN substring($1 from '^[^\.\(\)\/–]+' ) ELSE $1 END, '\s+', ' ', 'g'));
$$ LANGUAGE SQL IMMUTABLE;


CREATE TABLE oficial.jurisdicoes (
  id serial NOT NULL primary key,
  name text not null,  -- só o nome local
  abbrev text,
  lexname  text not null, -- herarquia completa
  id_pai bigint,
  info JSONb,
  UNIQUE(name,  id_pai),
  UNIQUE(abbrev,id_pai),
  UNIQUE(lexname)
);
INSERT INTO oficial.jurisdicoes (id,name,abbrev,lexname) VALUES 
  (1,'Brasil','BR','br'), 
  (2,'São Paulo','SP','br;sp'),
  (3,'Rio de Janeiro','RJ','br;rj') 
;
SELECT reset_idseq('oficial.jurisdicoes');
UPDATE oficial.jurisdicoes set id_pai=(select id from oficial.jurisdicoes where lexname='br') WHERE lexname ~ 'br;..';


CREATE TABLE oficial.autoridades (
  id serial NOT NULL primary key,
  id_pai  bigint,  -- REFERENCES cateorias(id)
  id_jurisdicao bigint NOT NULL REFERENCES oficial.jurisdicoes(id),
  name text not null,
  lexname text,
  iscanonico boolean, -- NULL para "nao sei"
  canonico int, -- quando iscanonico, ID do termo preferido
  UNIQUE(lexname),  
  UNIQUE(id_jurisdicao,id_pai,name)
);
-- revisar
INSERT INTO oficial.autoridades (id,name,id_jurisdicao,iscanonico) VALUES 
 (1,'DEFINIDO',1,true),  -- geral Brasil, 
 (2,'INDEFINIDO',2,true),
 (10,'SECRETARIA',2,true), -- geral Brasil, 
 (11,'SECRETARIA DA',2,false),
 (12,'SECRETARIA DO',2,false) 
;
SELECT reset_idseq('oficial.autoridades');

CREATE OR REPLACE FUNCTION oficial.autoridade_pai_byname(
	text, 
	int DEFAULT NULL
) RETURNS int AS $f$
	SELECT  id 
	FROM oficial.autoridades 
	WHERE oficial.limpa1($1)=name AND ($2 IS NULL OR $2=id_pai);
$f$  LANGUAGE SQL IMMUTABLE;


-- nivel 1
INSERT INTO oficial.autoridades (name,id_jurisdicao,id_pai) 
  SELECT DISTINCT oficial.limpa1(secretaria),2,10 
  FROM cateorias_tmp WHERE secretaria>''
  ORDER BY 1
;

-- nivel 2
INSERT INTO oficial.autoridades (name,id_jurisdicao,id_pai) 
  SELECT DISTINCT oficial.limpa1(departamento),2, oficial.autoridade_pai_byname(secretaria)
  FROM cateorias_tmp WHERE departamento>''
  ORDER BY 3,1
;


CREATE TABLE oficial.categorias (
  id serial NOT NULL primary key,
  name text not null,
  level smallint, --lexname?
  id_pai  bigint,  -- REFERENCES cateorias(id)
  iscanonico boolean, -- NULL para "nao sei"
  UNIQUE(id_pai,name)  
);
-- nivel 1,seções do DOM-SP
INSERT INTO oficial.categorias (name,level) 
  SELECT DISTINCT oficial.limpa1(secaodoc),1
  FROM categorias_tmp 
  WHERE secaodoc>'';
;

CREATE OR REPLACE FUNCTION oficial.categoria_pai_byname(
	text, 
	int DEFAULT NULL
) RETURNS int AS $f$
	SELECT  id 
	FROM oficial.categorias
	WHERE oficial.limpa1($1)=name AND ($2 IS NULL OR $2=id_pai);
$f$  LANGUAGE SQL IMMUTABLE;

-- nivel 2,seções do DOM-SP
INSERT INTO oficial.categorias (name,level,id_pai) 
  SELECT DISTINCT oficial.limpa1(secretaria),2, categoria_pai_byname(secaodoc)
  FROM categorias_tmp 
  WHERE secretaria>'';
;
```