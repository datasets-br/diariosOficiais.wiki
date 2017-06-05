Populando

```sql
CREATE TABLE cateorias_tmp (
  secaoDoc text,
  secretaria text,
  departamento text,
  divisao text,
  secao text
);
COPY cateorias_tmp FROM '/tmp/cateorias.csv' CSV HEADER;


CREATE SCHEMA oficial;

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
INSERT INTO oficial.jurisdicoes (name,abbrev,lexname) VALUES 
  ('Brasil','BR','br'),
  ('São Paulo','SP','br;sp'),
  ('Rio de Janeiro','RJ','br;rj')
;
UPDATE oficial.jurisdicoes set id_pai=(select id from oficial.jurisdicoes where lexname='br') WHERE lexname ~ 'br;..';


CREATE TABLE oficial.autoridades (
  id serial NOT NULL primary key,
  id_pai  bigint,  -- REFERENCES cateorias(id)
  id_jurisdicao bigint NOT NULL REFERENCES oficial.jurisdicoes(id),
  name text not null,
  lexname text,
  iscanonico boolean, -- NULL para "nao sei"
  UNIQUE(lexname),  
  UNIQUE(id_jurisdicao,id_pai,name)
);



CREATE TABLE categorias (
  id serial NOT NULL primary key,
  name text not null,
  level smallint,
  id_pai  bigint,  -- REFERENCES cateorias(id)
  iscanonico boolean, -- NULL para "nao sei"
  UNIQUE(id_pai,name)  
);
INSERT INTO categorias (name,level) VALUES 
 ('SECRETARIA',0)
;

SELECT setval(pg_get_serial_sequence('categorias', 'id'), 100) ;

INSERT INTO categorias (name,level,id_pai) 
  SELECT DISTINCT secretaria,1,1 FROM cateorias_tmp where secretaria>''
; --73

```