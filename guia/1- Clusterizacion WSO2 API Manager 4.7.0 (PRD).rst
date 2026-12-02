Manual de Implementación: Clúster Activo-Activo WSO2 API Manager 4.7.0
Rocky Linux 9 + JDK 21 + MariaDB (10.134.0.82) + Balanceador F5
================================================================================

:Versión del producto: WSO2 API Manager 4.7.0 (All-in-One)
:Entorno: Calidad / QA (POSAPI)
:Sistema Operativo: Rocky Linux 9.x (compatible con RHEL 9.6 probado oficialmente)
:Java Runtime: Temurin OpenJDK 21 (``/opt/java`` / ``/usr/lib/jvm/temurin-21-jdk``)
:Base de Datos: MariaDB en ``10.134.0.82`` (puertos ``3334`` y ``3335``, esquemas ``wso2am_db_posapi`` y ``wso2shared_db_posapi``)
:Driver JDBC Validado: ``mysql-connector-java-5.1.48.jar`` (``com.mysql.jdbc.Driver``)
:Balanceador: F5 (gestionado por equipo de redes; configuración F5 fuera de alcance)
:Nodos:
   - ``lrkqaappdckposapi01`` (``10.134.2.57``) — **Certificado y operativo**
   - ``lrkqaappdckposapi02`` (``10.134.2.58``) — **Pendiente de adecuación e inicio**
:Sincronización de artefactos: Sistema de archivos compartido NFS (``10.134.2.57:/srv/nfs/wso2_deployment_server``)
:Estado: Guía de implementación ajustada y validada en Nodo 1 (QA)

.. contents:: Tabla de Contenidos
   :depth: 3
   :local:

.. warning::

   **Aviso de certificación**: Este manual se basa en la documentación oficial de
   WSO2 API Manager 4.7.0 y en las pruebas realizadas sobre el entorno QA. No
   constituye una "certificación" formal emitida por WSO2.

   **Hallazgo crítico sobre MariaDB y Driver JDBC en WSO2 APIM 4.7.0**:
   Al utilizar ``mariadb-java-client-3.x.x.jar`` con ``org.mariadb.jdbc.Driver`` y
   ``jdbc:mariadb://...``, WSO2 APIM 4.7.0 falla al arrancar con el error
   ``Could not find DB type to load constants`` / ``Error occurred while initializing SQL Constants Manager``.
   **Solución validada**: Utilizar el conector MySQL ``mysql-connector-java-5.1.48.jar``
   con ``driver = "com.mysql.jdbc.Driver"`` y URLs ``jdbc:mysql://...`` incluyendo
   ``useServerPrepStmts=false`` (escapado como ``&amp;`` en ``deployment.toml``).

================================================================================
0. Topología y Preparación Previa
================================================================================

0.1 Topología Objetivo (Entorno QA)
------------------------------------

.. list-table:: Nodos y Componentes
   :header-rows: 1
   :widths: 30 30 40

   * - Rol
     - Hostname
     - IP / Identificador
   * - Nodo APIM 1 (Servidor NFS)
     - ``lrkqaappdckposapi01``
     - ``10.134.2.57``
   * - Nodo APIM 2 (Cliente NFS)
     - ``lrkqaappdckposapi02``
     - ``10.134.2.58``
   * - Base de Datos APIM
     - ``mariadb-qa-apim``
     - ``10.134.0.82:3334`` (``wso2am_db_posapi``)
   * - Base de Datos Shared
     - ``mariadb-qa-shared``
     - ``10.134.0.82:3335`` (``wso2shared_db_posapi``)
   * - VIP F5
     - ``api.tu-dominio.com``
     - Gestionada por equipo de redes

0.2 Elementos a Preparar de Antemano
-------------------------------------

- Archivo de certificado SSL del dominio (``wso2-posapi.crt``) y clave privada
  (``wso2-posapi.key``).
- Recurso **NFS compartido** exportado desde el Nodo 1
  (``10.134.2.57:/srv/nfs/wso2_deployment_server``) y montado en
  ``/opt/wso2am-4.7.0/repository/deployment/server`` de ambos nodos.
- Esquemas ``wso2am_db_posapi`` (puerto ``3334``) y ``wso2shared_db_posapi``
  (puerto ``3335``) creados en ``10.134.0.82`` con usuario ``wso2_prd_user`` y
  permisos desde ``10.134.2.57`` y ``10.134.2.58``.
- Archivo ``mysql-connector-java-5.1.48.jar`` disponible para colocar en
  ``/opt/wso2am-4.7.0/repository/components/lib/`` de ambos nodos.
- Acceso root/sudo a ambos nodos Rocky Linux 9.
- Conectividad de red verificada entre ``10.134.2.57`` y ``10.134.2.58``, y
  hacia ``10.134.0.82:3334`` y ``10.134.0.82:3335``.

**Puntos confirmados con el equipo de DBA (MariaDB 10.134.0.82)**:

.. list-table:: Parámetros de Base de Datos Validados
   :header-rows: 1
   :widths: 30 70

   * - Tema
     - Configuración Aplicada
   * - Política SSL
     - Se utiliza ``useSSL=false&amp;allowPublicKeyRetrieval=true&amp;useServerPrepStmts=false``
       en las cadenas JDBC.
   * - Codificación de caracteres
     - Esquemas ``wso2am_db_posapi`` y ``wso2shared_db_posapi`` creados con
       ``CHARACTER SET latin1 COLLATE latin1_bin``.
   * - Puertos de instancia
     - ``3334`` para ``wso2am_db_posapi`` y ``3335`` para ``wso2shared_db_posapi``
       en el host ``10.134.0.82``.
   * - Driver JDBC validado
     - ``mysql-connector-java-5.1.48.jar`` con clase ``com.mysql.jdbc.Driver``
       (reemplaza a ``mariadb-java-client-3.5.1.jar``).

================================================================================
1. Ajustes del Sistema Operativo (EJECUTAR ANTES DEL SERVICIO)
================================================================================

.. important::

   **Ejecutar esta fase completa antes de crear o habilitar el servicio
   ``wso2apim.service``.** Los límites de ``nofile`` y ``nproc`` deben estar
   vigentes para el usuario ``wso2`` antes de que systemd inicie el proceso
   Java. Si se configuran después, el proceso heredará los valores
   predeterminados del sistema y las restricciones no aplicarán.

**Realizar en ambos nodos (``10.134.2.57`` y ``10.134.2.58``):**

1.1 Límites de Descriptores de Archivos
----------------------------------------

.. code-block:: bash

   sudo tee /etc/security/limits.d/99-wso2.conf > /dev/null << 'EOF'
   wso2 soft nofile 65535
   wso2 hard nofile 65535
   wso2 soft nproc 32768
   wso2 hard nproc 32768
   EOF

Verificar que el usuario ``wso2`` puede aplicar los límites:

.. code-block:: bash

   su - wso2 -s /bin/bash -c "ulimit -n"

1.2 Parámetros del Kernel
--------------------------

.. code-block:: bash

   sudo tee /etc/sysctl.d/99-wso2.conf > /dev/null << 'EOF'
   vm.max_map_count = 262144
   net.core.somaxconn = 4096
   EOF
   sudo sysctl --system

Verificar:

.. code-block:: bash

   sysctl vm.max_map_count net.core.somaxconn

1.3 Sincronización Horaria
---------------------------

.. code-block:: bash

   sudo systemctl enable --now chronyd
   chronyc tracking
   # Verificar que el offset sea bajo (< 10 ms idealmente)

1.4 Configurar DNS Locales (``/etc/hosts``)
-------------------------------------------

.. code-block:: bash

   cat << 'EOF' | sudo tee -a /etc/hosts
   10.134.2.57 lrkqaappdckposapi01
   10.134.2.58 lrkqaappdckposapi02
   EOF

================================================================================
2. Descarga e Instalación de JDK 21
================================================================================

**Realizar en ambos nodos.**

WSO2 APIM 4.7.0 requiere **OpenJDK 21** (instalado en ``/opt/java`` o vía
paquete ``temurin-21-jdk``).

.. code-block:: bash

   # Verificar versión activa de Java
   /opt/java/bin/java -version
   # O si se instala vía repositorio:
   # sudo dnf install -y temurin-21-jdk

Configurar ``JAVA_HOME`` creando ``/etc/profile.d/java.sh``:

.. code-block:: bash

   sudo tee /etc/profile.d/java.sh > /dev/null << 'EOF'
   export JAVA_HOME=/opt/java
   export PATH=$JAVA_HOME/bin:$PATH
   EOF

Verificar:

.. code-block:: bash

   source /etc/profile.d/java.sh
   echo $JAVA_HOME
   java -version

================================================================================
3. Descarga e Instalación de WSO2 API Manager 4.7.0
================================================================================

**Realizar en ambos nodos.**

.. code-block:: bash

   # Crear usuario y grupo del sistema
   sudo groupadd -r wso2
   sudo useradd -r -g wso2 -d /opt/wso2am-4.7.0 -s /sbin/nologin wso2

   # Descomprimir en /opt/
   sudo unzip wso2am-4.7.0.zip -d /opt/
   sudo chown -R wso2:wso2 /opt/wso2am-4.7.0

.. note::

   **No iniciar el servicio todavía.** Primero completar toda la configuración
   de las fases siguientes.

================================================================================
4. Creación de Bases de Datos MariaDB y Driver JDBC
================================================================================

4.1 Creación de Esquemas y Usuario
-----------------------------------

**Ejecutar en el servidor de base de datos** ``10.134.0.82`` (instancias
``3334`` y ``3335``) o confirmar con el DBA:

.. code-block:: sql

   -- En instancia puerto 3334 (10.134.0.82:3334)
   CREATE DATABASE wso2am_db_posapi CHARACTER SET latin1 COLLATE latin1_bin;
   CREATE USER 'wso2_prd_user'@'10.134.2.57' IDENTIFIED BY 'credicard2026';
   CREATE USER 'wso2_prd_user'@'10.134.2.58' IDENTIFIED BY 'credicard2026';
   GRANT ALL PRIVILEGES ON wso2am_db_posapi.* TO 'wso2_prd_user'@'10.134.2.57';
   GRANT ALL PRIVILEGES ON wso2am_db_posapi.* TO 'wso2_prd_user'@'10.134.2.58';
   FLUSH PRIVILEGES;

   -- En instancia puerto 3335 (10.134.0.82:3335)
   CREATE DATABASE wso2shared_db_posapi CHARACTER SET latin1 COLLATE latin1_bin;
   CREATE USER 'wso2_prd_user'@'10.134.2.57' IDENTIFIED BY 'credicard2026';
   CREATE USER 'wso2_prd_user'@'10.134.2.58' IDENTIFIED BY 'credicard2026';
   GRANT ALL PRIVILEGES ON wso2shared_db_posapi.* TO 'wso2_prd_user'@'10.134.2.57';
   GRANT ALL PRIVILEGES ON wso2shared_db_posapi.* TO 'wso2_prd_user'@'10.134.2.58';
   FLUSH PRIVILEGES;

4.2 Inicialización de Esquemas
-------------------------------

**Ejecutar únicamente desde el Nodo 1 (``10.134.2.57``)** (ya ejecutado; **no
repetir en el Nodo 2** porque la base de datos es compartida):

.. code-block:: bash

   # Base de datos compartida (puerto 3335)
   mysql -h 10.134.0.82 -P 3335 -u wso2_prd_user -p wso2shared_db_posapi \
     < /opt/wso2am-4.7.0/dbscripts/mysql.sql

   # Base de datos APIM (puerto 3334)
   mysql -h 10.134.0.82 -P 3334 -u wso2_prd_user -p wso2am_db_posapi \
     < /opt/wso2am-4.7.0/dbscripts/apimgt/mysql.sql

4.3 Colocación del Driver JDBC Validado (MySQL Connector/J 5.1.48)
-------------------------------------------------------------------

.. important::

   No dejar ningún archivo ``mariadb-java-client-*.jar`` dentro de
   ``repository/components/lib/`` ni ``repository/components/dropins/``.
   Colocar únicamente ``mysql-connector-java-5.1.48.jar`` en **ambos nodos**.

.. code-block:: bash

   mkdir -p /opt/wso2am-4.7.0/jdbc_backup
   mv /opt/wso2am-4.7.0/repository/components/lib/*mariadb*.jar /opt/wso2am-4.7.0/jdbc_backup/ 2>/dev/null || true

   cp mysql-connector-java-5.1.48.jar \
     /opt/wso2am-4.7.0/repository/components/lib/
   chown wso2:wso2 \
     /opt/wso2am-4.7.0/repository/components/lib/mysql-connector-java-5.1.48.jar
   chmod 640 \
     /opt/wso2am-4.7.0/repository/components/lib/mysql-connector-java-5.1.48.jar

Verificar en ambos nodos:

.. code-block:: bash

   ls -la /opt/wso2am-4.7.0/repository/components/lib/mysql-connector-java-5.1.48.jar

================================================================================
5. Configuración de Keystore y Truststore
================================================================================

**Punto clave de un clúster activo-activo: ambos nodos deben usar exactamente
el mismo keystore y truststore.**

5.1 Generación en el Nodo 1 (``10.134.2.57``)
----------------------------------------------

.. code-block:: bash

   cd /opt/wso2am-4.7.0/repository/resources/security/
   cp -p wso2-posapi.crt wso2-posapi.crt.bak_$(date +%F_%H%M)
   cp -p wso2-posapi.key wso2-posapi.key.bak_$(date +%F_%H%M)
   
   openssl req -x509 -newkey rsa:2048 -nodes \
     -keyout wso2-posapi.key \
     -out wso2-posapi.crt \
     -days 365 \
     -subj "/C=VE/ST=Caracas/L=Caracas/O=Credicard/CN=posapi.credicard.com.ve" \
     -addext "subjectAltName=DNS:posapi.credicard.com.ve,DNS:localhost,DNS:lrkqaappdckposapi01,DNS:lrkqaappdckposapi02,IP:10.134.2.57,IP:10.134.2.58"
   
   # En ambos nodos:
   systemctl stop wso2apim
   
   # En Nodo 1 (10.134.2.57):
   cd /opt/wso2am-4.7.0/repository/resources/security/
   cp -p wso2carbon.jks wso2carbon.jks.bak_$(date +%F_%H%M)
   cp -p client-truststore.jks client-truststore.jks.bak_$(date +%F_%H%M)
   rm -f wso2carbon.p12 wso2carbon.jks
   
   openssl pkcs12 -export \
     -in wso2-posapi.crt \
     -inkey wso2-posapi.key \
     -name wso2carbon \
     -out wso2carbon.p12 \
     -passout pass:wso2carbon
   
   keytool -importkeystore \
     -srckeystore wso2carbon.p12 \
     -srcstoretype PKCS12 -srcstorepass wso2carbon \
     -destkeystore wso2carbon.jks \
     -deststoretype JKS -deststorepass wso2carbon -destkeypass wso2carbon
   
   keytool -delete -alias wso2carbon-posapi -keystore client-truststore.jks -storepass wso2carbon 2>/dev/null || true
   keytool -import -trustcacerts -alias wso2carbon-posapi \
     -file wso2-posapi.crt \
     -keystore client-truststore.jks \
     -storepass wso2carbon -noprompt
   
   chown wso2:wso2 wso2-posapi.crt wso2-posapi.key wso2carbon.jks wso2carbon.p12 client-truststore.jks
   
   # Copiar a Nodo 2 (10.134.2.58):
   scp wso2-posapi.crt wso2-posapi.key wso2carbon.jks wso2carbon.p12 client-truststore.jks \
     root@10.134.2.58:/opt/wso2am-4.7.0/repository/resources/security/
   ssh root@10.134.2.58 "chown wso2:wso2 \
     /opt/wso2am-4.7.0/repository/resources/security/wso2-posapi.crt \
     /opt/wso2am-4.7.0/repository/resources/security/wso2-posapi.key \
     /opt/wso2am-4.7.0/repository/resources/security/wso2carbon.jks \
     /opt/wso2am-4.7.0/repository/resources/security/wso2carbon.p12 \
     /opt/wso2am-4.7.0/repository/resources/security/client-truststore.jks"


**verificar**

.. code-block:: bash

   keytool -list -v -keystore wso2carbon.jks -alias wso2carbon -storepass wso2carbon

5.2 Replicación hacia el Nodo 2 (``10.134.2.58``)
--------------------------------------------------

.. code-block:: bash

   # Ejecutar en el Nodo 1 (10.134.2.57)
   rsync -avz /opt/wso2am-4.7.0/repository/resources/security/ \
     root@10.134.2.58:/opt/wso2am-4.7.0/repository/resources/security/

   # En el Nodo 2 (10.134.2.58) corregir propietario
   ssh root@10.134.2.58 \
     "chown -R wso2:wso2 /opt/wso2am-4.7.0/repository/resources/security/"

5.3 Verificar en Ambos Nodos
-----------------------------

.. code-block:: bash

   ls -la /opt/wso2am-4.7.0/repository/resources/security/wso2carbon.jks \
          /opt/wso2am-4.7.0/repository/resources/security/client-truststore.jks
   sha256sum /opt/wso2am-4.7.0/repository/resources/security/wso2carbon.jks \
             /opt/wso2am-4.7.0/repository/resources/security/client-truststore.jks

   keytool -list -v \
     -keystore /opt/wso2am-4.7.0/repository/resources/security/wso2carbon.jks \
     -storepass wso2carbon \
     -alias wso2carbon

================================================================================
6. Montaje del Sistema de Archivos Compartido NFS
================================================================================

**Mecanismo recomendado oficialmente para la sincronización de artefactos en
despliegues activo-activo All-in-One.**

6.1 Instalar Cliente/Servidor NFS en Ambos Nodos
-------------------------------------------------

.. code-block:: bash

   sudo dnf install -y nfs-utils

6.2 Configurar Servidor NFS en el Nodo 1 (``10.134.2.57``)
-----------------------------------------------------------

.. code-block:: bash

   sudo cp -rp /opt/wso2am-4.7.0/repository/deployment/server \
               /opt/wso2am-4.7.0/repository/deployment/server.bak
   sudo mkdir -p /srv/nfs/wso2_deployment_server
   sudo cp -rp /opt/wso2am-4.7.0/repository/deployment/server.bak/* \
               /srv/nfs/wso2_deployment_server/
   sudo chown -R wso2:wso2 /srv/nfs/wso2_deployment_server
   sudo ls -la /srv/nfs/wso2_deployment_server

Configurar ``/etc/exports`` y arrancar ``nfs-server`` en ``10.134.2.57``:

.. code-block:: bash

   cat << 'EOF' | sudo tee -a /etc/exports
   /srv/nfs/wso2_deployment_server 10.134.2.57(rw,sync,no_subtree_check,no_root_squash) 10.134.2.58(rw,sync,no_subtree_check,no_root_squash)
   EOF

   sudo exportfs -ra
   sudo systemctl enable --now nfs-server
   exportfs -v
   systemctl is-active nfs-server

6.3 Montar el Recurso NFS en Ambos Nodos (``10.134.2.57`` y ``10.134.2.58``)
-----------------------------------------------------------------------------

.. code-block:: bash

   # En el Nodo 2 respaldar antes de montar sobre el directorio existente
   sudo cp -rp /opt/wso2am-4.7.0/repository/deployment/server \
               /opt/wso2am-4.7.0/repository/deployment/server.bak

   # Agregar montaje permanente en /etc/fstab (en ambos nodos)
   grep -q "10.134.2.57:/srv/nfs/wso2_deployment_server" /etc/fstab || \
   echo "10.134.2.57:/srv/nfs/wso2_deployment_server /opt/wso2am-4.7.0/repository/deployment/server nfs4 defaults,_netdev,noatime 0 0" | sudo tee -a /etc/fstab

   sudo systemctl daemon-reload
   sudo mount -a

Verificar montaje y escritura compartida en ambos nodos:

.. code-block:: bash

   df -hT /opt/wso2am-4.7.0/repository/deployment/server
   ls -la /opt/wso2am-4.7.0/repository/deployment/server/

================================================================================
7. Configuración Completa de deployment.toml
================================================================================

**En ambos nodos** realizar respaldo previo:

.. code-block:: bash

   cp /opt/wso2am-4.7.0/repository/conf/deployment.toml \
      /opt/wso2am-4.7.0/repository/conf/deployment.toml.bak_$(date +%F_%H%M)

7.1 Obtener Clave ``[encryption]`` desde el Nodo 1
---------------------------------------------------

.. important::

   La clave ``[encryption].key`` (64 caracteres hexadecimales) y la contraseña
   de ``[super_admin]`` en ``10.134.2.58`` deben ser **exactamente las mismas**
   que ya están configuradas en ``10.134.2.57``.

Para copiar la clave ya generada en ``10.134.2.57``:

.. code-block:: bash

   # Ejecutar en 10.134.2.57 para obtener el valor exacto
   grep -A 2 '^\[encryption\]' /opt/wso2am-4.7.0/repository/conf/deployment.toml

7.2 Plantilla Completa de ``deployment.toml`` (Ajustada para QA)
-----------------------------------------------------------------

.. note::

   En ``10.134.2.57`` usar ``node_ip = "10.134.2.57"``.
   En ``10.134.2.58`` usar ``node_ip = "10.134.2.58"``.
   El resto de parámetros (``[encryption]``, ``[super_admin]``, ``[database.*]``,
   ``[keystore.tls]``, ``[truststore]`` y ``[[apim.throttling.url_group]]``)
   deben ser idénticos en ambos nodos.

.. code-block:: toml

   [server]
   hostname = "api.tu-dominio.com"
   node_ip = "10.134.2.58"
   base_path = "${carbon.protocol}://${carbon.host}:${carbon.management.port}"
   server_role = "default"

   [transport.https.properties]
   proxyPort = 443

   [super_admin]
   username = "admin"
   password = "TU_PASSWORD_ADMIN_QA"
   create_admin_account = true

   [encryption]
   key = "MISMA_CLAVE_HEX_64_CARACTERES_DEL_NODO_1"

   [user_store]
   type = "database_unique_id"

   [database.apim_db]
   type = "mysql"
   url = "jdbc:mysql://10.134.0.82:3334/wso2am_db_posapi?useSSL=false&amp;allowPublicKeyRetrieval=true&amp;useServerPrepStmts=false"
   username = "wso2_prd_user"
   password = "**credicard2026**"
   driver = "com.mysql.jdbc.Driver"

   [database.apim_db.pool_options]
   maxActive = 80
   maxWait = 60000
   testOnBorrow = true
   validationQuery = "SELECT 1"

   [database.shared_db]
   type = "mysql"
   url = "jdbc:mysql://10.134.0.82:3335/wso2shared_db_posapi?useSSL=false&amp;allowPublicKeyRetrieval=true&amp;useServerPrepStmts=false"
   username = "wso2_prd_user"
   password = "**credicard2026**"
   driver = "com.mysql.jdbc.Driver"

   [database.shared_db.pool_options]
   maxActive = 80
   maxWait = 60000
   testOnBorrow = true
   validationQuery = "SELECT 1"

   [database.local]
   url = "jdbc:h2:./repository/database/WSO2CARBON_DB;DB_CLOSE_ON_EXIT=FALSE;DB_CLOSE_DELAY=-1"

   [keystore.tls]
   file_name = "wso2carbon.jks"
   type = "JKS"
   password = "wso2carbon"
   alias = "wso2carbon"
   key_password = "wso2carbon"

   [truststore]
   file_name = "client-truststore.jks"
   type = "JKS"
   password = "wso2carbon"

   [apim]
   gateway_type = "Regular,APK,AWS,Azure,Kong,Envoy,APIPlatform"

   [[apim.gateway.environment]]
   name = "Production and Sandbox"
   type = "hybrid"
   display_in_api_console = true
   description = "Gateway Cluster QA 4.7.0"
   show_as_token_endpoint_url = true
   service_url = "https://localhost:${mgt.transport.https.port}/services/"
   username = "${admin.username}"
   password = "${admin.password}"
   ws_endpoint = "ws://api.tu-dominio.com:9099"
   wss_endpoint = "wss://api.tu-dominio.com:8099"
   http_endpoint = "http://api.tu-dominio.com:80"
   https_endpoint = "https://api.tu-dominio.com:443"

   [apim.sync_runtime_artifacts.gateway]
   gateway_labels = ["Default"]

   [[oauth.extensions.token_types]]
   name = "JWT"
   issuer = "org.wso2.is.key.manager.tokenpersistence.issuer.ExtendedJWTTokenIssuer"

   [apim.analytics]
   enable = false
   type = "moesif"

   [apim.ai]
   enable = true
   key = ""

   [apim.key_manager]
   enable_lightweight_apikey_generation = true

   [apim.cors]
   allow_origins = "*"
   allow_methods = ["GET","PUT","POST","DELETE","PATCH","OPTIONS"]
   allow_headers = ["authorization","Access-Control-Allow-Origin","Content-Type","SOAPAction","apikey","Internal-Key"]
   allow_credentials = false

   [apim.throttling]
   enable_unlimited_tier = true
   enable_header_based_throttling = false
   enable_jwt_claim_based_throttling = false
   enable_query_param_based_throttling = false

   [[apim.throttling.url_group]]
   traffic_manager_urls = ["tcp://10.134.2.57:9611", "tcp://10.134.2.58:9611"]
   traffic_manager_auth_urls = ["ssl://10.134.2.57:9711", "ssl://10.134.2.58:9711"]
   type = "loadbalance"

   [[event_handler]]
   name = "userPostSelfRegistration"
   subscriptions = ["POST_ADD_USER"]

   [service_provider]
   sp_name_regex = "^[\\sa-zA-Z0-9._-]*$"

   [[event_listener]]
   id = "token_revocation"
   type = "org.wso2.carbon.identity.core.handler.AbstractIdentityHandler"
   name = "org.wso2.is.notification.ApimOauthEventInterceptor"
   order = 1

   [event_listener.properties]
   notification_endpoint = "https://localhost:${mgt.transport.https.port}/internal/data/v1/notify"
   username = "${admin.username}"
   password = "${admin.password}"
   'header.X-WSO2-KEY-MANAGER' = "default"

   [oauth.grant_type.token_exchange]
   enable = true
   allow_refresh_tokens = true
   iat_validity_period = "1h"

7.3 Verificación de Parámetros Clave en ``deployment.toml``
------------------------------------------------------------

.. code-block:: bash

   chown wso2:wso2 /opt/wso2am-4.7.0/repository/conf/deployment.toml
   grep -nE "node_ip|type\s*=|driver\s*=|jdbc:|10\.134\.2\.(57|58)" \
     /opt/wso2am-4.7.0/repository/conf/deployment.toml

Confirmar que las URLs JDBC contengan ``&amp;`` (no ``&`` sin escapar) y
``useServerPrepStmts=false``.

================================================================================
8. Configuración del Servicio systemd (ÚLTIMO PASO ANTES DE ARRANCAR)
================================================================================

.. important::

   **Crear el servicio systemd solamente después de haber completado las
   secciones 1 (límites del SO), 6 (NFS) y 7 (deployment.toml).**

**Realizar en ambos nodos:**

.. code-block:: bash

   sudo tee /etc/systemd/system/wso2apim.service > /dev/null << 'EOF'
   [Unit]
   Description=WSO2 API Manager 4.7.0
   After=network-online.target remote-fs.target
   Wants=network-online.target

   [Service]
   Type=forking
   User=wso2
   Group=wso2
   Environment="JAVA_HOME=/opt/java"
   Environment="JVM_MEM_OPTS=-Xms4g -Xmx4g"
   ExecStart=/opt/wso2am-4.7.0/bin/api-manager.sh start
   ExecStop=/opt/wso2am-4.7.0/bin/api-manager.sh stop
   PIDFile=/opt/wso2am-4.7.0/wso2carbon.pid
   LimitNOFILE=65535
   Restart=on-failure
   RestartSec=15

   [Install]
   WantedBy=multi-user.target
   EOF

   sudo systemctl daemon-reload
   sudo systemctl enable wso2apim

================================================================================
9. Firewall (Reglas Simétricas)
================================================================================

**Las reglas deben ser simétricas**: cada nodo debe permitir el tráfico
proveniente del otro nodo (incluyendo NFS en el Nodo 1) y de la subred del F5.

9.1 Puertos Requeridos entre Nodos (``10.134.2.57`` ↔ ``10.134.2.58``)
-----------------------------------------------------------------------

.. list-table:: Puertos de Comunicación Interna del Clúster
   :header-rows: 1
   :widths: 20 30 50

   * - Puerto
     - Protocolo
     - Propósito
   * - 4000
     - TCP
     - Hazelcast / comunicación de clúster
   * - 9611
     - TCP
     - Traffic Manager (binary)
   * - 9711
     - TCP
     - Traffic Manager (SSL)
   * - 5672
     - TCP
     - Broker / mensajería interna
   * - 2049
     - TCP
     - NFSv4 (hacia servidor NFS ``10.134.2.57``)

9.2 Puertos desde la Subred del F5 y Estaciones de Administración
------------------------------------------------------------------

.. list-table:: Puertos de Acceso Externo / F5
   :header-rows: 1
   :widths: 20 30 50

   * - Puerto
     - Protocolo
     - Propósito
   * - 9443
     - TCP
     - Portales (Carbon, Publisher, DevPortal, Admin)
   * - 8243
     - TCP
     - Gateway HTTPS (Pass-through)
   * - 8280
     - TCP
     - Gateway HTTP (si aplica en QA)

9.3 Aplicación en Nodo 1 (``10.134.2.57``)
-------------------------------------------

.. code-block:: bash

   # Permitir tráfico desde el Nodo 2 (10.134.2.58)
   sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.134.2.58" port port="4000" protocol="tcp" accept'
   sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.134.2.58" port port="9611-9711" protocol="tcp" accept'
   sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.134.2.58" port port="5672" protocol="tcp" accept'
   sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.134.2.58" port port="2049" protocol="tcp" accept'

   # Permitir tráfico desde subred del F5
   sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<SUBRED_F5>" port port="9443" protocol="tcp" accept'
   sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<SUBRED_F5>" port port="8243" protocol="tcp" accept'

   sudo firewall-cmd --reload

9.4 Aplicación en Nodo 2 (``10.134.2.58``)
-------------------------------------------

.. code-block:: bash

   # Permitir tráfico desde el Nodo 1 (10.134.2.57)
   sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.134.2.57" port port="4000" protocol="tcp" accept'
   sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.134.2.57" port port="9611-9711" protocol="tcp" accept'
   sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.134.2.57" port port="5672" protocol="tcp" accept'

   # Permitir tráfico desde subred del F5
   sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<SUBRED_F5>" port port="9443" protocol="tcp" accept'
   sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<SUBRED_F5>" port port="8243" protocol="tcp" accept'

   sudo firewall-cmd --reload

================================================================================
10. Inicio, Certificación por Nodo y Verificación del Clúster
================================================================================

10.1 Estado del Nodo 1 (``10.134.2.57`` — Certificado)
-------------------------------------------------------

El Nodo 1 ya fue iniciado y certificado con los siguientes resultados:

- ``wso2apim.service`` activo (``active (running)``) ejecutándose bajo usuario ``wso2``.
- Puertos locales en ``LISTEN``: ``9443``, ``8243``, ``8280``, ``9611``, ``9711``, ``9099``, ``8099``.
- Respuestas HTTP locales: ``https://localhost:9443/carbon/`` → ``302``,
  ``https://localhost:9443/api/am/admin/v4/settings`` → ``200``.
- Sin errores ``Could not find DB type to load constants`` ni excepciones SQL.

10.2 Procedimiento de Inicio y Certificación del Nodo 2 (``10.134.2.58``)
-------------------------------------------------------------------------

Una vez completadas las fases 1 a 9 en ``10.134.2.58``:

.. code-block:: bash

   sudo systemctl start wso2apim
   sudo tail -f /opt/wso2am-4.7.0/repository/logs/wso2carbon.log

Esperar a ver ``WSO2 Carbon started in X sec`` y ejecutar la certificación:

.. code-block:: bash

   # 1. Servicio y proceso Java bajo usuario wso2
   systemctl status wso2apim --no-pager -l
   ps -ef | grep -i "[w]so2am\|java"

   # 2. Puertos locales en LISTEN
   ss -tlnp | grep -E "9443|8243|8280|9611|9711|9099|8099"

   # 3. Respuesta HTTP local
   curl -k -s -o /dev/null -w "carbon=%{http_code}\n" https://localhost:9443/carbon/
   curl -k -s -o /dev/null -w "admin_api=%{http_code}\n" https://localhost:9443/api/am/admin/v4/settings

   # 4. Conectividad de Throttling mutua entre ambos nodos (puertos 9611 y 9711)
   timeout 3 bash -c 'cat < /dev/null > /dev/tcp/10.134.2.57/9711' && echo "OK 57:9711" || echo "FALLO 57:9711"

En el Nodo 1 (``10.134.2.57``), confirmar que cesan los reintentos de
``DataEndpointConnectionWorker`` hacia ``10.134.2.58:9711``:

.. code-block:: bash

   timeout 3 bash -c 'cat < /dev/null > /dev/tcp/10.134.2.58/9711' && echo "OK 58:9711" || echo "FALLO 58:9711"
   tail -n 30 /opt/wso2am-4.7.0/repository/logs/wso2carbon.log

10.3 Pruebas desde Navegador Web
---------------------------------

Si la estación de trabajo alcanza directamente el puerto ``9443`` o mediante
túnel SSH (``ssh -L 9443:10.134.2.57:9443 usuario@10.134.2.57``):

- **Carbon Management Console**: ``https://<IP_O_HOSTNAME>:9443/carbon/``
- **API Publisher**: ``https://<IP_O_HOSTNAME>:9443/publisher``
- **Developer Portal**: ``https://<IP_O_HOSTNAME>:9443/devportal``
- **Admin Portal**: ``https://<IP_O_HOSTNAME>:9443/admin``

.. note::

   Para que el flujo de login OAuth2 (``/oauth2/authorize``) en Publisher,
   DevPortal y Admin Portal redirija correctamente antes de publicar el VIP F5,
   agregar temporalmente en el archivo ``hosts`` de la PC cliente el
   ``hostname`` definido en ``[server]`` apuntando a la IP del nodo bajo prueba.

10.4 Matriz de Pruebas de Aceptación del Clúster
-------------------------------------------------

.. list-table:: Acta de Validación Técnica
   :header-rows: 1
   :widths: 10 25 40 25

   * - ID
     - Caso de Prueba
     - Procedimiento
     - Resultado Esperado
   * - **TC-01**
     - Acceso a Portales vía F5
     - Ingresar a ``https://api.tu-dominio.com/publisher`` y
       ``https://api.tu-dominio.com/devportal``.
     - Login exitoso sin ``:9443`` en la URL.
   * - **TC-02**
     - Publicación y Sincronización de API
     - Crear y publicar una API de prueba en Publisher; verificar
       sincronización entre nodos vía NFS y persistencia en MariaDB.
     - API visible en DevPortal y disponible en ambos nodos.
   * - **TC-03**
     - Balanceo Activo-Activo del Gateway
     - Generar token y ejecutar 20 peticiones ``curl -k`` al endpoint del
       Gateway; inspeccionar logs de acceso en ambos nodos.
     - Ambas instancias atienden peticiones con HTTP ``200``.
   * - **TC-04**
     - Failover ante Caída del Nodo 1
     - Detener ``wso2apim`` en ``10.134.2.57`` mientras se envían peticiones
       continuas al Gateway.
     - F5 redirige el 100% del tráfico a ``10.134.2.58`` sin pérdida.
   * - **TC-05**
     - Reincorporación del Nodo 1
     - Iniciar ``wso2apim`` en ``10.134.2.57`` y verificar ``wso2carbon.log``.
     - Nodo 1 se reincorpora y F5 vuelve a distribuir tráfico.

================================================================================
11. Plan de Rollback (Contingencia)
================================================================================

**Si se detecta una incidencia crítica durante la ventana de implementación,
ejecutar en este orden:**

1. **Detener servicios en ambos nodos:**

   .. code-block:: bash

      sudo systemctl stop wso2apim

2. **Restaurar respaldos de ``deployment.toml``, conectores JDBC y keystores:**

   .. code-block:: bash

      # Restaurar deployment.toml respaldado en cada nodo
      cp -p /opt/wso2am-4.7.0/repository/conf/deployment.toml.bak_<FECHA> \
            /opt/wso2am-4.7.0/repository/conf/deployment.toml
      chown wso2:wso2 /opt/wso2am-4.7.0/repository/conf/deployment.toml

3. **Revertir cambios en la base de datos** (solo si es necesario y
   coordinado con el DBA):

   - Si los esquemas fueron creados en esta ventana y no contienen datos:
     ``DROP DATABASE wso2am_db_posapi; DROP DATABASE wso2shared_db_posapi;``
   - Si contienen datos: restaurar desde el respaldo lógico del DBA.

4. **Desmontar NFS** (si se montó en esta ventana):

   .. code-block:: bash

      sudo umount /opt/wso2am-4.7.0/repository/deployment/server
      # Eliminar la línea correspondiente de /etc/fstab

5. **Coordinar con el equipo de F5** la deshabilitación o reversión del pool
   si el servicio no queda operativo.

6. **Reiniciar el servicio anterior validado** (si existe una versión previa)
   y confirmar disponibilidad de portales y Gateway.

================================================================================
12. Resumen de Riesgos y Recomendaciones
================================================================================

.. list-table:: Matriz de Compatibilidad y Riesgos
   :header-rows: 1
   :widths: 30 20 50

   * - Elemento
     - Estado
     - Observación
   * - JDK 21 (``/opt/java``)
     - Compatible
     - Probado oficialmente para WSO2 APIM 4.7.0.
   * - Rocky Linux 9
     - Compatible
     - Compatible con RHEL 9.6 probado oficialmente.
   * - MariaDB + Driver JDBC
     - **Mitigado**
     - ``mariadb-java-client-3.x`` falla con ``Could not find DB type``.
       Usar ``mysql-connector-java-5.1.48.jar`` con ``com.mysql.jdbc.Driver`` y
       ``useServerPrepStmts=false``.
   * - NFS compartido
     - Recomendado
     - Exportado desde ``10.134.2.57:/srv/nfs/wso2_deployment_server``; depende
       de la disponibilidad del Nodo 1 como servidor NFS en QA.
   * - Clustering Hazelcast
     - Opcional
     - No habilitado por defecto; el estándar activo-activo oficial se basa
       en BD + NFS compartidos y ``[[apim.throttling.url_group]]``.
   * - Configuración de sistema (limits/sysctl)
     - **Obligatorio antes del servicio**
     - Si se omite, el proceso Java no heredará los límites correctos.
   * - Reglas de firewall simétricas
     - **Obligatorio**
     - Verificar puertos ``9611``, ``9711``, ``4000``, ``5672``, ``2049``
       (NFS) entre nodos y ``9443``/``8243`` desde F5.
