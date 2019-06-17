Sample table users is used by sampleApplicationName to do blah blah

Initial query that generated table users is:

`create table users (id serial , name varchar(255), password varchar(255), balance float(2));`


***

<details><summary>public.stock backup</summary>
<p>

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


<details><summary>public.revenue backup</summary>
<p>


```
--
-- PostgreSQL database dump
--

-- Dumped from database version 10.6
-- Dumped by pg_dump version 11.2

-- Started on 2019-06-14 13:32:25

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
-- TOC entry 3795 (class 1262 OID 16400)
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
-- Name: revenue; Type: TABLE; Schema: public; Owner: texas_mule
--

CREATE TABLE public.revenue (
    description text NOT NULL,
    funds numeric(15,2) NOT NULL,
    name text NOT NULL,
    date date NOT NULL,
    id integer NOT NULL
);


ALTER TABLE public.revenue OWNER TO texas_mule;

--
-- TOC entry 197 (class 1259 OID 16426)
-- Name: revenue_id_seq; Type: SEQUENCE; Schema: public; Owner: texas_mule
--

CREATE SEQUENCE public.revenue_id_seq
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


ALTER TABLE public.revenue_id_seq OWNER TO texas_mule;

--
-- TOC entry 3797 (class 0 OID 0)
-- Dependencies: 197
-- Name: revenue_id_seq; Type: SEQUENCE OWNED BY; Schema: public; Owner: texas_mule
--

ALTER SEQUENCE public.revenue_id_seq OWNED BY public.revenue.id;


--
-- TOC entry 3666 (class 2604 OID 16428)
-- Name: revenue id; Type: DEFAULT; Schema: public; Owner: texas_mule
--

ALTER TABLE ONLY public.revenue ALTER COLUMN id SET DEFAULT nextval('public.revenue_id_seq'::regclass);


--
-- TOC entry 3668 (class 2606 OID 16425)
-- Name: revenue id_idx; Type: CONSTRAINT; Schema: public; Owner: texas_mule
--

ALTER TABLE ONLY public.revenue
    ADD CONSTRAINT id_idx PRIMARY KEY (id);


--
-- TOC entry 3796 (class 0 OID 0)
-- Dependencies: 3
-- Name: SCHEMA public; Type: ACL; Schema: -; Owner: texas_mule
--

REVOKE ALL ON SCHEMA public FROM rdsadmin;
REVOKE ALL ON SCHEMA public FROM PUBLIC;
GRANT ALL ON SCHEMA public TO texas_mule;
GRANT ALL ON SCHEMA public TO PUBLIC;


-- Completed on 2019-06-14 13:32:29

--
-- PostgreSQL database dump complete
--


```

</p>
</details>


<details><summary>public.expenses backup</summary>
<p>


```
--
-- PostgreSQL database dump
--

-- Dumped from database version 10.6
-- Dumped by pg_dump version 11.2

-- Started on 2019-06-14 13:35:53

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
-- TOC entry 3795 (class 1262 OID 16400)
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
-- TOC entry 197 (class 1259 OID 16408)
-- Name: expenses; Type: TABLE; Schema: public; Owner: texas_mule
--

CREATE TABLE public.expenses (
    id integer NOT NULL,
    organization text NOT NULL,
    description text NOT NULL,
    amount numeric NOT NULL,
    date date NOT NULL,
    quantity numeric(4,0) NOT NULL
);


ALTER TABLE public.expenses OWNER TO texas_mule;

--
-- TOC entry 196 (class 1259 OID 16406)
-- Name: expenses_id_seq; Type: SEQUENCE; Schema: public; Owner: texas_mule
--

CREATE SEQUENCE public.expenses_id_seq
    AS integer
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;


ALTER TABLE public.expenses_id_seq OWNER TO texas_mule;

--
-- TOC entry 3797 (class 0 OID 0)
-- Dependencies: 196
-- Name: expenses_id_seq; Type: SEQUENCE OWNED BY; Schema: public; Owner: texas_mule
--

ALTER SEQUENCE public.expenses_id_seq OWNED BY public.expenses.id;


--
-- TOC entry 3666 (class 2604 OID 16411)
-- Name: expenses id; Type: DEFAULT; Schema: public; Owner: texas_mule
--

ALTER TABLE ONLY public.expenses ALTER COLUMN id SET DEFAULT nextval('public.expenses_id_seq'::regclass);


--
-- TOC entry 3668 (class 2606 OID 16416)
-- Name: expenses expenses_pkey; Type: CONSTRAINT; Schema: public; Owner: texas_mule
--

ALTER TABLE ONLY public.expenses
    ADD CONSTRAINT expenses_pkey PRIMARY KEY (id);


--
-- TOC entry 3796 (class 0 OID 0)
-- Dependencies: 3
-- Name: SCHEMA public; Type: ACL; Schema: -; Owner: texas_mule
--

REVOKE ALL ON SCHEMA public FROM rdsadmin;
REVOKE ALL ON SCHEMA public FROM PUBLIC;
GRANT ALL ON SCHEMA public TO texas_mule;
GRANT ALL ON SCHEMA public TO PUBLIC;


-- Completed on 2019-06-14 13:35:57

--
-- PostgreSQL database dump complete
--


```

</p>
</details>