Sample table users is used by sampleApplicationName to do blah blah

Initial query that generated table users is:

`create table users (id serial , name varchar(255), password varchar(255), balance float(2));`


***

<details><summary>DB1-backup_sql.txt</summary>
<p>

#### yes, even hidden code blocks!

```
--
-- PostgreSQL database dump
--

-- Dumped from database version 10.6
-- Dumped by pg_dump version 11.2

-- Started on 2019-06-14 13:28:55

SET statement_timeout = 0;
SET lock_timeout = 0;
SET idle_in_transaction_session_timeout = 0;
SET client_encoding = 'UTF8';
SET standard_conforming_strings = on;
SELECT pg_catalog.set_config('search_path', '', false);
SET check_function_bodies = false;
SET client_min_messages = warning;
SET row_security = off;

--
-- TOC entry 3792 (class 1262 OID 16400)
-- Name: project_3; Type: DATABASE; Schema: -; Owner: texas_mule
--

CREATE DATABASE project_3 WITH TEMPLATE = template0 ENCODING = 'UTF8' LC_COLLATE = 'en_US.UTF-8' LC_CTYPE = 'en_US.UTF-8';


ALTER DATABASE project_3 OWNER TO texas_mule;

\connect project_3

SET statement_timeout = 0;
SET lock_timeout = 0;
SET idle_in_transaction_session_timeout = 0;
SET client_encoding = 'UTF8';
SET standard_conforming_strings = on;
SELECT pg_catalog.set_config('search_path', '', false);
SET check_function_bodies = false;
SET client_min_messages = warning;
SET row_security = off;

SET default_tablespace = '';

SET default_with_oids = false;

--
-- TOC entry 196 (class 1259 OID 16406)
-- Name: stock; Type: TABLE; Schema: public; Owner: texas_mule
--

CREATE TABLE public.stock (
    ticker_symbol text NOT NULL,
    company_name text,
    organization_name text NOT NULL,
    amount_spent numeric,
    shares numeric
);


ALTER TABLE public.stock OWNER TO texas_mule;

--
-- TOC entry 3665 (class 2606 OID 16415)
-- Name: stock stock_pkey; Type: CONSTRAINT; Schema: public; Owner: texas_mule
--

ALTER TABLE ONLY public.stock
    ADD CONSTRAINT stock_pkey PRIMARY KEY (organization_name, ticker_symbol);


--
-- TOC entry 3793 (class 0 OID 0)
-- Dependencies: 3
-- Name: SCHEMA public; Type: ACL; Schema: -; Owner: texas_mule
--

REVOKE ALL ON SCHEMA public FROM rdsadmin;
REVOKE ALL ON SCHEMA public FROM PUBLIC;
GRANT ALL ON SCHEMA public TO texas_mule;
GRANT ALL ON SCHEMA public TO PUBLIC;


-- Completed on 2019-06-14 13:28:58

--
-- PostgreSQL database dump complete
--


```

</p>
</details>


<details><summary>DB2-backup_sql.txt</summary>
<p>

#### yes, even hidden code blocks!

```python
print("hello world!")
```

</p>
</details>


<details><summary>DB3-backup_sql.txt</summary>
<p>

#### yes, even hidden code blocks!

```python
print("hello world!")
```

</p>
</details>