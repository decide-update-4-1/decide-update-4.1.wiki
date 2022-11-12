### Estructura de un commit

`<tipo>` : `<asunto>`<br>
<línea en blanco><br>
`<cuerpo>`<br>


### Tipo
El tipo corresponderá a una de las siguientes categorías:

* feat (nueva funcionalidad)
* fix (corrección de bugs)
* docs (actualización de documentación)
* refactor (refactorización de código)
* test (incorporación o modificación de tests)
* conf (modificación de archivos de configuración)
* research (incorporación de código bajo investigación, puede ser no funcional)

### Asunto

Consiste en una breve descripción del problema que se ha tratado y que debe de comenzar con un verbo en participio. Se referenciará la issue correspondiente (en caso de existir) tal que: `#<ID_issue>`


### Cuerpo

Se utilizará en caso de que el asunto no sea suficientemente descriptivo.

### Ejemplo
------------------------------------------------------------------------------

conf : Actualizado docker-compose.yml #1

------------------------------------------------------------------------------

### Nota 
En caso de que el integrante del grupo prefiera utilizar una plantilla para sus commit, debe configurarla tal que:

```shell
git config --global commit.template ./.gitmessage.txt
```
```shell
git config --global core.editor "gedit -s"
```
Y posteriormente el siguiente:
```shell
git commit
```