# Práctica LDAP: autenticación de Apache contra OpenLDAP

En esta práctica he montado un servidor OpenLDAP con usuarios y grupos y he configurado Apache para que el acceso a una zona privada de la web se valide contra ese directorio. Todo está hecho con máquinas virtuales de Vagrant y he usado como dominio `ignacio.test`.

No he puesto las contraseñas en este documento ni en el repositorio. Donde salen, aparecen como `********`.

## Las máquinas

He creado un `Vagrantfile` con tres máquinas Debian 12 (`debian/bookworm64`), cada una con su script de provisión en la carpeta `provision/`:

- **dns** (`dns.ignacio.test`, 192.168.57.5): el servidor DNS de la red.
- **negocio** (`negocio.ignacio.test`, 192.168.57.7): el servidor web con Apache.
- **ldap** (`ldap.ignacio.test`, 192.168.57.8): el servidor OpenLDAP.

Para levantarlas basta con hacer `vagrant up`. Algo que no sabía y me costó un poco: la caja de Debian no comparte la carpeta del proyecto en tiempo real, sino que la copia con rsync al arrancar. Así que cada vez que creaba o modificaba un LDIF en mi equipo tenía que ejecutar `vagrant rsync ldap` para que apareciera dentro de la máquina, en `/vagrant`.

## Instalación de OpenLDAP

Dentro de la máquina `ldap` instalé el servidor (`slapd`) y las herramientas de línea de comandos (`ldap-utils`):

```bash
sudo apt update
sudo apt install -y slapd ldap-utils
```

Después lo reconfiguré con `sudo dpkg-reconfigure slapd`. Puse `ignacio.test` como dominio y "Empresa S.A." como organización, y le di una contraseña al administrador. A partir del dominio, slapd crea la raíz del árbol, `dc=ignacio,dc=test`, y la cuenta de administrador `cn=admin,dc=ignacio,dc=test`.

Para comprobar que se había creado bien, hice una búsqueda sobre la raíz:

```bash
sudo ldapsearch -Q -LLL -Y EXTERNAL -H ldapi:/// -b "dc=ignacio,dc=test"
```

![ldapsearch de la estructura base](img/01-ldapsearch-base.png)

En el enunciado el ejemplo muestra `o: tunombre.test`, pero a mí me sale `o: Empresa S.A.`. Tiene sentido, porque es el nombre de organización que puse en la reconfiguración.

## Estructura del directorio

Organicé el árbol con dos unidades organizativas, una para usuarios y otra para grupos. Al final quedó así:

```
dc=ignacio,dc=test
├── cn=admin
├── cn=ldap-reader        (cuenta que usa Apache para consultar)
├── ou=Usuarios
│   └── uid=jdoe
└── ou=Grupos
    └── cn=webusers       (memberUid: jdoe)
```

Todos los datos están en ficheros LDIF dentro de `files/ldif/`, y los fui cargando con `ldapadd` como administrador:

```bash
ldapadd -x -D "cn=admin,dc=ignacio,dc=test" -W -f /vagrant/files/ldif/<fichero>.ldif
```

El orden importa, porque no se puede crear una entrada si su "padre" no existe todavía. Por eso lo primero fue `unidades_organizativas.ldif`, con las OU `Usuarios` y `Grupos`:

![ldapadd de las OUs](img/02-ldapadd-ous.png)

Luego cargué `grupos.ldif`, con el grupo `webusers` (de tipo `posixGroup` y con `gidNumber` 2000). Los miembros se indican con el atributo `memberUid`, que guarda el nombre de usuario como texto (`jdoe`) y no la ruta completa de su entrada. Por eso pude crear el grupo antes que el usuario sin que diera error.

Para el usuario `jdoe` primero generé su contraseña cifrada con `slappasswd`. Este comando devuelve un hash `{SSHA}`, que es lo que se guarda en el LDIF. Así la contraseña nunca aparece en claro en el fichero. Cada vez que lo ejecutas sale un hash distinto, porque usa una sal aleatoria.

![slappasswd para jdoe](img/04-slappasswd-jdoe.png)

Con el hash ya puesto en `usuarios.ldif`, cargué el usuario. Tiene las clases `inetOrgPerson`, `posixAccount` y `shadowAccount`, y le puse `gidNumber: 2000` para que su grupo principal sea `webusers`.

![ldapadd del usuario jdoe](img/05-ldapadd-usuario.png)

## Comprobar que el usuario puede autenticarse

Antes de meterme con Apache comprobé que `jdoe` podía iniciar sesión en LDAP con su contraseña, usando `ldapwhoami`:

```bash
ldapwhoami -x -D "uid=jdoe,ou=Usuarios,dc=ignacio,dc=test" -W
```

La primera vez me equivoqué y puse `-d` en minúscula. Esa opción es la de depuración y espera un número, así que daba error. Con `-D` en mayúscula, que es la que indica el usuario, funcionó:

![ldapwhoami correcto](img/06-ldapwhoami-ok.png)

Y con una contraseña incorrecta, LDAP la rechaza como era de esperar:

![ldapwhoami con contraseña incorrecta](img/07-ldapwhoami-error.png)

## Integración con Apache

### La cuenta ldap-reader

Para validar a los usuarios, Apache tiene que conectarse a LDAP, buscar al usuario y mirar a qué grupos pertenece. Podría hacerlo con la cuenta `admin`, pero no es buena idea: esa cuenta puede modificar todo el directorio, y su contraseña quedaría escrita en la configuración de Apache. Por eso creé una cuenta solo para consultar, `cn=ldap-reader,dc=ignacio,dc=test`, en el fichero `ldap-reader.ldif` (también con la contraseña cifrada con `slappasswd`).

Esta cuenta necesita poder leer los usuarios de `ou=Usuarios` y el atributo `memberUid` de los grupos. Lo comprobé con estas dos búsquedas, y las dos terminaron con `result: 0 Success`:

```bash
ldapsearch -x -D "cn=ldap-reader,dc=ignacio,dc=test" -W \
  -b "ou=Usuarios,dc=ignacio,dc=test" "(&(objectClass=inetOrgPerson)(uid=jdoe))" dn uid

ldapsearch -x -D "cn=ldap-reader,dc=ignacio,dc=test" -W \
  -b "cn=webusers,ou=Grupos,dc=ignacio,dc=test" "(objectClass=posixGroup)" cn memberUid
```

![ldap-reader busca a jdoe y lee el grupo webusers](img/08-reader-busquedas.png)

He dejado los permisos que trae Debian por defecto, que dejan leer pero no escribir. Eso sí, no limitan la lectura solo a esta cuenta, así que en un entorno real habría que afinar las ACL.

### La zona privada

En la máquina `negocio` instalé Apache y creé la carpeta que quería proteger, con una página de prueba:

```bash
sudo apt install -y apache2 curl
sudo install -d /var/www/html/privado
echo 'Acceso validado mediante LDAP.' | sudo tee /var/www/html/privado/index.html
```

### La configuración de Apache

Creé el fichero `/etc/apache2/conf-available/ldap-auth.conf` con lo siguiente:

```apache
<Location "/privado">
    AuthType Basic
    AuthName "Acceso LDAP"
    AuthBasicProvider ldap
    AuthLDAPURL "ldap://192.168.57.8:389/ou=Usuarios,dc=ignacio,dc=test?uid?sub?(objectClass=inetOrgPerson)"
    AuthLDAPBindDN "cn=ldap-reader,dc=ignacio,dc=test"
    AuthLDAPBindPassword "********"
    AuthLDAPGroupAttribute memberUid
    AuthLDAPGroupAttributeIsDN off
    Require ldap-group cn=webusers,ou=Grupos,dc=ignacio,dc=test
</Location>
```

Con `AuthType Basic` el navegador muestra la típica ventana de usuario y contraseña, y `AuthName` es el texto que aparece en esa ventana. `AuthBasicProvider ldap` le dice a Apache que esas credenciales las compruebe contra LDAP y no contra un fichero de contraseñas.

La línea más importante es `AuthLDAPURL`, que indica dónde y cómo buscar a los usuarios. Tiene el formato `ldap://servidor:puerto/base?atributo?alcance?filtro`. En mi caso:

- `192.168.57.8:389` es el servidor LDAP y su puerto. También podría poner `ldap.ignacio.test` si la máquina negocio usa nuestro DNS.
- `ou=Usuarios,dc=ignacio,dc=test` es la rama donde busca, la base.
- `uid` es el atributo que compara con el nombre que escribe el usuario. Así, si alguien escribe "jdoe", busca la entrada con `uid=jdoe`.
- `sub` hace que busque en esa rama y en todo lo que cuelga de ella.
- `(objectClass=inetOrgPerson)` es el filtro: solo tiene en cuenta entradas que sean personas.

`AuthLDAPBindDN` y `AuthLDAPBindPassword` son la cuenta y la contraseña con las que Apache se conecta para hacer esa búsqueda, es decir, `ldap-reader`.

La autorización por grupo la hacen las tres últimas líneas. `Require ldap-group` hace que solo entren los miembros de `webusers`. `AuthLDAPGroupAttribute memberUid` indica en qué atributo del grupo están los miembros. Y `AuthLDAPGroupAttributeIsDN off` es necesario porque en `memberUid` guardamos el nombre de usuario (`jdoe`) y no el DN completo. Sin esa opción, Apache buscaría `uid=jdoe,ou=Usuarios,...` en el grupo, no lo encontraría y denegaría el acceso.

Resumiendo, cuando alguien intenta entrar en `/privado` pasa esto:

1. Apache pide usuario y contraseña.
2. Se conecta a LDAP como `ldap-reader` y busca la entrada del usuario con la URL de arriba.
3. Intenta iniciar sesión en LDAP con esa entrada y la contraseña que ha escrito el usuario. Si falla, devuelve un 401.
4. Si la contraseña es buena, comprueba que el usuario aparece en `memberUid` del grupo `webusers`. Si no aparece, también devuelve un 401.
5. Si todo está bien, muestra la página.

Como el fichero tiene la contraseña de `ldap-reader` en claro, le quité los permisos de lectura al resto de usuarios y no lo he subido al repositorio. Después activé los módulos y la configuración, y recargué Apache:

```bash
sudo chmod 600 /etc/apache2/conf-available/ldap-auth.conf
sudo a2enmod ldap authnz_ldap
sudo a2enconf ldap-auth
sudo apache2ctl configtest
sudo systemctl reload apache2
```

## Pruebas

Probé el acceso con `curl` desde la máquina negocio:

```bash
curl -i -u jdoe http://192.168.57.7/privado/
```

Con la contraseña correcta de jdoe, Apache devuelve `200 OK` y la página:

![curl con acceso autorizado](img/10-curl-200.png)

Con una contraseña incorrecta, devuelve `401 Unauthorized`:

![curl con acceso denegado](img/11-curl-401.png)

Por último, esta es la búsqueda sobre todo el árbol con todos los datos ya cargados. Aparecen las 6 entradas: la raíz, las dos OU, el grupo, el usuario y la cuenta ldap-reader.

```bash
ldapsearch -x -D "cn=admin,dc=ignacio,dc=test" -W -b "dc=ignacio,dc=test"
```

![ldapsearch del árbol completo (parte 1)](img/12a-arbol-completo.png)

![ldapsearch del árbol completo (parte 2)](img/12b-arbol-completo.png)

## Cosas a tener en cuenta

Esta configuración sirve para la práctica, pero no la usaría tal cual en producción:

- Todo va sin cifrar: Apache por HTTP y LDAP por el puerto 389. Las contraseñas viajan en claro por la red. Lo correcto sería usar HTTPS en Apache y LDAPS (puerto 636) o StartTLS en LDAP.
- La contraseña de `ldap-reader` está en texto plano en la configuración de Apache. Por eso el fichero tiene permisos 600 y no está en Git.
- Que Apache use una cuenta de solo lectura en vez del administrador limita el daño si esa contraseña se filtra. Aun así, habría que ajustar las ACL para que solo esa cuenta pueda leer lo que necesita.
