# Database(s)

The VRE databases run in an instance on CERNs Database On Demand (DBOD). The instance is called `vre` and connections details can be found in [tbag](https://github.com/cern-vre/cern-vre/wiki/Developer-Setup#tbag-password-safe).

URL: https://dbod.web.cern.ch/
User Guide: https://dbod-user-guide.web.cern.ch/

At the moment there are three central databases in the `vre` `postgres` instance:

* `rucio` for the Rucio Helm Chart Installation `rucio-cvre-*`
* `reana` for the REANA Helm Chart Installation `reana-cvre-*`
* `jhub` for the Zero to JupyterHub Helm Installation `jhub-cvre-*`

The output of the PSQL `\l` command:

```bash
List of databases
   Name    |   Owner   | Encoding |   Collate   |    Ctype    | ICU Locale | Locale Provider |   Access privileges   
-----------+-----------+----------+-------------+-------------+------------+-----------------+-----------------------
 admin     | <output-omitted>     | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            | 
 dod_dbmon | <output-omitted> | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            | 
 dod_pmm   | <output-omitted>    | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            | 
 jhub      | <output-omitted>       | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            | 
 postgres  | <output-omitted>   | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            | 
 reana     | <output-omitted>      | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            | 
 rucio     | <output-omitted>      | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            | =Tc/admin            +
           |           |          |             |             |            |                 | admin=CTc/admin      +
           |           |          |             |             |            |                 | rucio=CTc/admin
 template0 | <output-omitted>  | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            | =c/postgres          +
           |           |          |             |             |            |                 | postgres=CTc/postgres
 template1 | <output-omitted>   | UTF8     | en_US.UTF-8 | en_US.UTF-8 |            | libc            | =c/postgres          +
           |           |          |             |             |            |                 | postgres=CTc/postgres
(9 rows)
```

Additional databases may be added, see the [PSQL section](https://github.com/cern-vre/cern-vre/wiki/Developer-Setup#psql-cli-postgres). This requires adding the host to `pg_hba.conf` (edit on the DBOD Dashboard - see DBOD docs and [here](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html):

```bash
..
# TYPE  DATABASE        USER            ADDRESS                 METHOD
host   <db>        <user>               0.0.0.0/0                      md5
..
```


