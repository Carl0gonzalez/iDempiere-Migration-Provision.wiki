# Guía de migración

## Preparación y descarga

Prepara un destino Ubuntu x86_64 con systemd y PostgreSQL local. Confirma el espacio para aplicación, base restaurada y adjuntos. En la estación de trabajo como tu usuario habitual, clona los scripts y cópialos a un directorio privado en cada servidor.

```bash
git clone --branch feature/multi-version-support https://github.com/Carl0gonzalez/iDempiere-Migration-Provision.git
cd iDempiere-Migration-Provision
for host in source.example.org destination.example.org; do
  ssh "operator@$host" 'install -d -m 700 "$HOME/erp-move"'
  scp export.sh provision.sh restore-db.sh "operator@$host:erp-move/"
done
```

## Origen y transferencia

En el servidor origen como operador con sudo, confirma la ruta de la instancia, servicio, Java, puertos, versión de PostgreSQL y adjuntos. Este ejemplo supone PostgreSQL 13 en 5432. Adapta esos valores a tu instalación.

```bash
cd ~/erp-move
umask 077
sudo bash export.sh --base /opt/erp --instance demo-erp --dry-run
sudo bash export.sh --base /opt/erp --instance demo-erp
sudo -u postgres /usr/lib/postgresql/13/bin/pg_dump -p 5432 -Fc demo_erp > demo-erp.dmp
sha256sum demo-erp.dmp > demo-erp.dmp.sha256
```

Desde la misma sesión en origen, transfiere el paquete y el respaldo por SSH. Sustituye el nombre del paquete por el generado.

```bash
rsync -av --partial -e ssh demo-erp-20260101-120000.tar.gz{,.sha256} demo-erp.dmp{,.sha256} operator@destination.example.org:erp-move/
```

## Destino

Como operador con sudo en destino, prepara el sistema y verifica el paquete. Si la ruta de Java original es personalizada, instala sus binarios compatibles en esa ruta. Si APT no ofrece la versión original de PostgreSQL, prepara el clúster explícitamente antes de continuar.

```bash
sudo apt-get update
sudo apt-get install python3 iproute2 tar locales postgresql-client-common postgresql-common
cd ~/erp-move
sha256sum -c demo-erp-20260101-120000.tar.gz.sha256
bash provision.sh --package demo-erp-20260101-120000.tar.gz --dry-run
sudo bash provision.sh --package demo-erp-20260101-120000.tar.gz
sha256sum -c demo-erp.dmp.sha256
sudo install -o idempiere -g "$(id -gn idempiere)" -m 600 demo-erp.dmp /opt/erp/demo-erp/data/ExpDat.dmp
sudo bash restore-db.sh --base /opt/erp --instance demo-erp --dry-run
sudo bash restore-db.sh --base /opt/erp --instance demo-erp
```

El servicio debe estar detenido y la base vacía antes de restaurar. Importa únicamente respaldos propios y confiables. Copia los adjuntos por separado y comprueba permisos. Aísla correo, schedulers e integraciones. Arranca manualmente como operador en destino con `sudo systemctl start demo-erp.service`. Revisa `sudo journalctl -u demo-erp.service -b`, HTTPS, plugins y adjuntos. En la consola OSGi local compara `ss` con el inventario de origen.

Para el corte definitivo, congela escrituras en origen antes de obtener el dump y la última sincronización de adjuntos. Conserva un punto de retorno y documenta cómo reconciliar datos si hubo escrituras en destino. [Almacenamiento](https://github.com/Carl0gonzalez/iDempiere-Migration-Provision/wiki/External-Storage-and-Attachments) · [Corte y rollback](https://github.com/Carl0gonzalez/iDempiere-Migration-Provision/wiki/Production-Cutover-and-Rollback)
