1. Como anadir una nueva RSE - simple, independientemente de si es S3 o no.
O1. Directamente desde Rucio CLI  (rucio-admin rse methods) - As'i lo hace ATLAS (Dudas preguntad a Mario)
O2. Mediante CRIC; Cosas buenas: Grapgical interface, el script que lo inyecta en Rucio ya esta hecho. Cosas malas: Hay que entender al menos la base del script (Cosa buena de esto; alba os deja un script preparado para debugar), si cric desaparece, hay que replanificar, hay que entender al menos la base de cric.

Esta doc. esta basadaa en CRIC pq asi lo hacemos en ESCAPE:
Service: res

Como anadir una nueva RSE en CRIC: (https://escape-cric.cern.ch/)
Paso 1: Crear un nuevo Site.
Site Name == RSE Name
VO Name == ESCAPE
State == ACTIVE
List Resources - Sites chequeas que todo ok

Paso 2: Crear una Storage Unit
Storage Unit Name == RSE Name
ExperimentSite == El que acabas de crear
Object State == ACTIVE

Paso 3: Crear una neuva RSE
RSE Name == RSE Name
Storage Unit == La que acabas de crear
Storage resource == res (res) CREO XD!
Deterministic == Concepto de Rucio, depende de la RSE, normalmente son True
Volatile == False
Verify Checksum == IMPORTANTE!!!!! DEPENDE DE SI ES S3 O NO. --> Si no es S3 == True / Si es S3 == False
Impl == IMPORTANTE!! DEPENDE DE SI ES S3 O NO. --> Si no es S3 == rucio.rse.protocols.gfal.Default / Si es S3 == rucio.rse.protocols.gfal.NoRename
Object State == ACTIVE

Una vez hecho esto, haces rucio list-rses y la ves
Por que la ves? Gracias al cric-rucio-syn cron QUE SE EJECUTA EN FUNCION DEL SCHEDULER (*15 m)(https://github.com/ESCAPE-WP2/Utilities-and-Operations-Scripts/blob/master/cric-rucio-sync/sync_cric_rucio.py)
Le das 1 minuto de cortes'ia pq se tiene que inyectar en la DB.

Que falta para que la RSE funcione completamente?
POS EL PROTOCOLO SINO COMO CARAJOS VAMOS A HABLAR CON EL SE

Paso 1: Crear el protocolo- Create new protocol button
Service == res
Name == NombreRSE-protocol
Favlour == protocolo (Si es s3, ==s3s)
Impl == lo mismo de arriba
Endpoint == pos el endpoint
Basepath == / + Si es s3 == nombre del bucket  , Si no es s3 == /path
Object State == Active (!! cuidao)

Tip, albaconsejito del dia: Core > Storage Protocols pa verlos todos, chequead que tienen y pillad ejemplos basados en la misma tecnologia

Paso 2: PARA CADA UNO DE LOS METODOS/ACTIVITIES: Usar el protocolo- Use new protocol button
Valores: el protocolo creado, 1-1, activity la que hayas marcado.

Yasta!!!
PERO si quieres aceptar tokens
Associated Params --> New param --> oidc_support == True


SI ES S3!!!! (http://rucio.cern.ch/documentation/s3_rse_config/)
PASO 1 ANTES DE ABRIR CRIC Y ANTES DE NADA!!!!!
Verificar que tienes acceso correcto, y que puedes leer y escribir (Esto lo deberiais haber probado en cualquier caso sea s3 o no, pero bueno)
- anades rse igual q explicamos antes, usamos CRIC en ESCAPE.
- Impl == rucio.rse.protocols.gfal.NoRename
- IMPORTANTISIMO!!! verify checksum FALSE. CUANDO CREEIS EL RSE, SINO LUEGO DESDE LA INFO NO SE VE Y OS VAIS A LIAR. SI OS HABEIS OLVIDADO, SIMPLEMENTE DADLE A EDITAR y lo seteais a False.
Configuracion generica ya estaria. Ahora cambios en los atributos!!!! (Atributos (Rucio)==Associated Params(CRIC) - lo digo pa que no os lie la doc. de rucio)
Pos ahora ya toca anadir atributos especificos de S3 -Associated Params en CRIC!!!
sign_url: s3
skip_upload_stat: True
verify_checksum: False - Esto si es mediante cric como ya he dicho 99 veces, se hace desde la config general de los atributos de CRIC
strict_copy: True
s3_url_style: path(default)  - "complejo" Se necesita mucha teoria para entenderlo. Pero basicamente poned el path default y si no funciona llorad a rucio

Paso 3: secreto rse-accounts.cfg
explicar bien en la doc
restart del server

Paso 4: 