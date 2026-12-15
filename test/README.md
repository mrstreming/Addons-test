# Mi primer módulo

Addon mínimo destinado a Odoo 20. Sirve para comprobar que Odoo detecta e
instala los módulos de este repositorio. No añade modelos, menús ni datos.

## Instalación

### Odoo.sh

1. Comprueba en Odoo.sh que el proyecto está conectado a este repositorio y que
   la rama `development` está en la etapa **Development**. Confirma también que
   la versión de Odoo del proyecto coincide con la del manifiesto (20.0).
2. Sube el código a `development` y espera a que su build termine correctamente.
3. Abre la base de datos con **Connect**. Si el módulo no se ha instalado
   automáticamente según los ajustes de la rama, activa el modo desarrollador,
   actualiza la lista de aplicaciones, quita el filtro «Aplicaciones» y busca
   «Mi primer módulo» (`test`). Instálalo.
4. Comprueba que el módulo figura como instalado y que no hay errores en los
   registros. No aparecerá ningún menú nuevo: el módulo es mínimo.
5. Tras validar dev, fusiona `development` en la rama asignada a **Staging** y
   repite las comprobaciones. Staging utiliza una copia de la base de producción;
   la instalación hecha en dev no se transfiere a esa base.
6. Tras validar staging, fusiona el código en la rama que Odoo.sh tenga asignada
   a **Production**, con una copia recuperable previa. Instala `test` en esa base
   si aún no está instalado. Las instalaciones realizadas en staging tampoco
   se transfieren a producción.

Odoo.sh detecta los addons del repositorio; no necesitas modificar manualmente
el `addons_path` para este módulo. Las etapas se asignan en Odoo.sh y no se
deducen del nombre de la rama. Comprueba cuál es la rama de producción real
antes de fusionar cambios.

Referencia: [Crear un módulo en Odoo.sh](https://www.odoo.com/documentation/master/administration/odoo_sh/getting_started/first_module.html).

### Servidor propio

1. Añade la ruta absoluta de este repositorio al `addons_path` de tu instancia.
2. Reinicia Odoo, activa el modo desarrollador y actualiza la lista de aplicaciones.
3. En Aplicaciones, quita el filtro «Aplicaciones» y busca el nombre técnico `test`
   o «Mi primer módulo».
4. Instala el módulo.

También puedes instalarlo desde la línea de comandos, usando la configuración
de tu instancia:

```bash
odoo -c /ruta/odoo.conf -d base_de_datos -i test --stop-after-init
```

La versión del manifiesto corresponde a Odoo 20; la instalación debe validarse
en una instancia de esa versión. El repositorio no incluye el servidor Odoo.
