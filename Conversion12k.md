## Procedimiento para "convertir" la **ROM**  (Linux)


Los cartuchos con juegos de Soren Gust tienen una longitud de exactamente **12288** bytes (12 KB). Este formato solo es valido en emuladores.

Para poder utilizarlos en una consola real o en una FPGA, hace falta "grabar" una **EPROM** de 16KB dejando el primer kilobyte de cada banco de 4K en blanco. Una forma sencilla de hacerlo es la siguiente:

* Generar un fichero vacio de 1KB 

       `$ fallocate -l 1k blank.bin`

* Partir la rom original en cuatro trozos.

      `$ split -n 4 new_ktaa.bin`

* "pegar" todos los trozos ocupando el primer kb del banco con el fichero vacio.

       `$ cat blank.bin xaa blank.bin xab blank.bin xac blank.bin xad > ktaa.bin`

La ROM resultatnte debe medir exactamente **16384** Bytes.