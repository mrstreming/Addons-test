# Addons-test
Desarrollos personalizados de Odoo

## Módulos

- [Mi primer módulo](test/README.md) (`test`): módulo mínimo de prueba destinado a Odoo 20.

## Flujo de pruebas y despliegue

El orden de promoción del código es `development` → `staging` → `production`.
Cada rama debe estar asociada a su entorno de Odoo y a una base de datos propia.
Los nombres de las ramas, por sí solos, no configuran los despliegues.
En Odoo.sh, comprueba la asignación de etapas y sigue la
[guía del módulo](test/README.md#odoosh). Si la rama de producción tiene otro
nombre, utiliza la que esté asignada a Production en el proyecto.

1. **Dev (`development`):** desplegar el módulo `test`, actualizar la lista de
   aplicaciones e instalarlo siguiendo su guía. Comprobar que aparece como
   instalado, que no hay errores en los registros y que Odoo sigue funcionando.
   Este módulo no añade menús ni pantallas.
2. **Staging (`staging`):** después de validar dev, abrir una solicitud de cambios
   de `development` a `staging`. Desplegar el código aprobado y repetir la
   instalación y las comprobaciones en la base de datos de staging. Si `test`
   ya está instalado, actualizarlo en lugar de instalarlo de nuevo.
3. **Producción (`production`):** después de validar staging, abrir una solicitud
   de cambios de `staging` a `production`. Antes de desplegar, disponer de una
   copia recuperable de la base de datos y del filestore. Instalar o actualizar
   `test` y comprobar su estado y los registros del entorno.

Los cambios de código se promueven entre ramas; las bases de datos de dev y
staging no se copian a producción. Si una etapa falla, corregir en development
y repetir la validación antes de avanzar.

La validación local de sintaxis no sustituye las pruebas de instalación en Odoo.
