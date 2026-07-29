# DB2 Telegraf

DB2 Telegraf - un plugin de [Telegraf](https://www.influxdata.com/time-series-platform/telegraf/) para recolectar algunas métricas de rendimiento para la [base de datos IBM DB2](https://www.ibm.com/products/db2-database).

El colector enviará los datos a un [InfluxDB](https://www.influxdata.com/products/influxdb/) especificado.

Luego, [Grafana](https://grafana.com/) puede visualizar y analizar los datos en tableros.

![db2-overview](screenshots/db2-overview.png)

## Requisitos previos

- Telegraf
- DB2 Client v9.7+ para sistemas operativos similares a UNIX

## Instalación

Asumiendo que ya tienes InfluxDB y Grafana ejecutándose en algún lugar de tu red.

Para el DB2 Client, también necesitas cargar `bin/*.sh` en el directorio HOME del usuario en el que instales el cliente DB2.

Para Telegraf, debes configurar tu Telegraf basándote en el archivo `telegraf-db2.conf`.

En mi caso, tengo 2 instancias de Telegraf ejecutándose en el host, una es la predeterminada y la otra es para el DB2client.

Por lo tanto, creé 2 archivos de configuración separados para Telegraf y systemd.

- /etc/telegraf/telegraf-db2.conf
- /etc/systemd/system/telegraf-db2.service

Inicia el servicio de Telegraf

```shell
systemctl start telegraf-db2
```

## Más capturas de pantalla

![db2-overview-2](screenshots/db2-overview-2.png)

![db2-db-stats](screenshots/db2-db-stats.png)

![db2-db-stats-2](screenshots/db2-db-stats-2.png)
