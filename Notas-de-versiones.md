En este documento se pueden ver las características desarrolladas en cada una de las versiones del sistema ordenadas de manera que la última versión se muestra en primer lugar. El número de versión desplegada en el sistema se muestra en la parte inferior derecha de la aplicación y debe coincidir con la última versión de este documento.
> _NOTA IMPORTANTE: Si el número de versión que aparece en el sistema es el correcto pero no aparecen correctamente las mejoras o modificaciones de la versión, es posible que el usuario tenga una versión antigua almacenada en el navegador. Para poder borrar esa copia antigua en el navegador y tener el sistema actualizado con las últimas mejoras y modificaciones de versión, siga los pasos detallados en la [[guía de reinicialización de aplicación](https://www.youtube.com/watch?v=AFHCqx_QKq0)]._

## v2.12.0
- [Notas de snapshot de esta versión](https://github.com/isa-group/governify-service-sabius-wiki/wiki/Notas-de-snapshots#ss180627)
- Mejoras principales:
    - Cambios y arreglos menores.

## v2.11.2
- [Notas de snapshot de esta versión](https://github.com/isa-group/governify-service-sabius-wiki/wiki/Notas-de-snapshots#ss180627)
- Mejoras principales:
    - Corregidos algunos errores de visualización de los informes de grupo en móviles y pantallas grandes (Issue [#543](https://github.com/isa-group/governify-service-sabius/issues/543)).
    - En el Snapshot Browser, las publicaciones que tienen un código de tipo desconocido, ahora se clasifican como "Otro", en lugar de "Revista" o "Conferencia" (Issue [#583](https://github.com/isa-group/governify-service-sabius/issues/583)).

## v2.10.1
- [Notas de snapshot de esta versión](https://github.com/isa-group/governify-service-sabius-wiki/wiki/Notas-de-snapshots#ss180612)
- Mejoras principales:
    - Se ha corregido un error que provocaba que, al crear un grupo personalizado con dos investigadores que se llaman igual y con distinto ORCID o AuthorID, se detectaba como duplicado, cuando no debería (Issue [#479](https://github.com/isa-group/governify-service-sabius/issues/479)).
    - En el informe individual, ahora es posible buscar investigadores por ORCID, además de por nombre (Issue [#538](https://github.com/isa-group/governify-service-sabius/issues/538)).

## v2.9.0
- [Notas de snapshot de esta versión](https://github.com/isa-group/governify-service-sabius-wiki/wiki/Notas-de-snapshots#ss180612)
- Mejoras principales:
    - En el informe individual, ahora es posible buscar investigadores por nombre (se muestra una lista desplegable actualizada conforme se escribe) (Issues [#535](https://github.com/isa-group/governify-service-sabius/issues/535) y [#516](https://github.com/isa-group/governify-service-sabius/issues/516)).
    - Se ha añadido un formulario para rellenar o actualizar los datos personales (Issue [#432](https://github.com/isa-group/governify-service-sabius/issues/432)).
    - Se ha corregido un error que provocaba que no se pudiera iniciar sesión en algunos casos (Issue [#531](https://github.com/isa-group/governify-service-sabius/issues/531)).

## v2.8.1
- [Notas de snapshot de esta versión](https://github.com/isa-group/governify-service-sabius-wiki/wiki/Notas-de-snapshots#ss180530)
- Mejoras principales:
    - Se han corregido algunos investigadores que aparecían sin categoría donde más han publicado en algunos años en los informes de grupo (Issue [#502](https://github.com/isa-group/governify-service-sabius/issues/502)).
    - Se ha cambiado el gráfico del informe de grupo: el eje X representa el % de publicaciones en Q1, el eje Y representa el nº de publicaciones y el tamaño del círculo representa el impacto normalizado (Issue [#526](https://github.com/isa-group/governify-service-sabius/issues/526)).
    - Se ha corregido el error que hacía que al cambiar entre "artículos y conferencias" y "solo artículos" en el informe de grupo, no cambiaran las estadísticas del grupo (Issue [#500](https://github.com/isa-group/governify-service-sabius/issues/500)).
    - Se han corregido algunos investigadores que mostraban un número de citas "NaN" en el informe individual (Issue [#525](https://github.com/isa-group/governify-service-sabius/issues/525)).
    - Se han corregido algunos caracteres en los nombres de investigadores que se mostraban incorrectamente (tildes, eñes, etc.) (Issue [#495](https://github.com/isa-group/governify-service-sabius/issues/495)).

## 2.7.2
- [Notas de snapshot de esta versión](https://github.com/isa-group/governify-service-sabius-wiki/wiki/Notas-de-snapshots#ss180530)
- Mejoras principales:
    - Cambios menores y correcciones en el aspecto de la interfaz (Issues [#517](https://github.com/isa-group/governify-service-sabius/issues/517), [#503](https://github.com/isa-group/governify-service-sabius/issues/503), [#487](https://github.com/isa-group/governify-service-sabius/issues/487), [#484](https://github.com/isa-group/governify-service-sabius/issues/484), [#508](https://github.com/isa-group/governify-service-sabius/issues/508) y [#512](https://github.com/isa-group/governify-service-sabius/issues/512))
    - Se ha creado un gráfico en el informe de grupo para mostrar visualmente el número de publicaciones de cada investigador, su impacto normalizado y % de publicaciones en Q1 (Issues [#504](https://github.com/isa-group/governify-service-sabius/issues/504) y [#524](https://github.com/isa-group/governify-service-sabius/issues/524)).
    - Se ha añadido una explicación sobre las estadísticas del grupo en el informe de grupo, señalada con un asterisco y mostrada al pie de la página (Issue [#511](https://github.com/isa-group/governify-service-sabius/issues/511)).
    - Se ha cambiado el asterisco de "Nombre categoría" en los informes de grupo por el símbolo ⓘ. Además, ahora el tooltip aparece al pasar el ratón por encima de la categoría, no solo del símbolo, y es más grande y más visible (Issues [#510](https://github.com/isa-group/governify-service-sabius/issues/510) y [#509](https://github.com/isa-group/governify-service-sabius/issues/509)).
    - En el informe de grupo, cuando este no tiene ningún investigador correcto, se muestra la lista de errores desplegada por defecto (Issue [#505](https://github.com/isa-group/governify-service-sabius/issues/505)).
    - Se ha añadido un nuevo campo en las estadísticas de grupo del informe de grupo: "Número de investigadores con publicaciones entre 2013 y 2016" (Issue [#506](https://github.com/isa-group/governify-service-sabius/issues/506)).
    - En el informe de grupo variable, los autores sin publicaciones en el período 2013-2016 se muestran desmarcados por defecto (Issue [#507](https://github.com/isa-group/governify-service-sabius/issues/507)).
    - Se ha añadido la gestión de errores en los informes de grupo para que si ocurre algún error en el servidor, se le muestre al usuario en la interfaz (Issue [#493](https://github.com/isa-group/governify-service-sabius/issues/493)).
    - Se han corregido los casos en los que no aparecían valores medios en los informes de grupo cuando no había ningún investigador con publicaciones entre 2013 y 2016 (Issue [#494](https://github.com/isa-group/governify-service-sabius/issues/494)).

## v2.6.5
- [Notas de snapshot de esta versión](https://github.com/isa-group/governify-service-sabius-wiki/wiki/Notas-de-snapshots#ss180515)

- Mejoras principales:

    - Se ha redimensionado el logo para evitar problemas en pantallas con alta resolución (Issue [#463](https://github.com/isa-group/governify-service-sabius/issues/463)).
    - Se ha actualizado el informe de grupo (SCOPUS) con nuevas mejoras (Issues [#419](https://github.com/isa-group/governify-service-sabius/issues/419), [#420](https://github.com/isa-group/governify-service-sabius/issues/420) y [#417](https://github.com/isa-group/governify-service-sabius/issues/417)):
        - Disminución del tiempo de respuesta del servidor.
        - Si el informe ya ha sido calculado con anterioridad, la respuesta es casi inmediata.
        - Mayor fluidez en la interfaz: el botón "Desplegar todos" ahora no muestra ningún aviso, dado que la carga es instantánea.
        - Se ha arreglado el error de los investigadores que mostraban "no-subject-area" en el campo de "Nombre área/categoría". Ahora todos deberían mostrar el área correcta.
    - Se ha añadido un nuevo informe de grupo flexible, que permite recalcular los valores medios del grupo en función de los investigadores seleccionados (Issue [#464](https://github.com/isa-group/governify-service-sabius/issues/464)).
    - Ahora los errores en los informes de grupos se muestran como una lista desplegable.

## v2.4.0
- [Notas de snapshot de esta versión](https://github.com/isa-group/governify-service-sabius-wiki/wiki/Notas-de-snapshots#ss180515)
- Mejoras principales:
    - Se ha incluido un link al navegador de snapshots. (Issue [#421](https://github.com/isa-group/governify-service-sabius/issues/421))
    - Se han añadido links para verificar los ORCIDs en cada autor. (Issue [#409](https://github.com/isa-group/governify-service-sabius/issues/409))
    - Ahora se guarda la última opción elegida en el Informe de grupo. (Issue [#414](https://github.com/isa-group/governify-service-sabius/issues/414))
    - En el despliegue de datos de cada autor ahora aparece la suma de las medias ponderasdas de cada año. (Issue [#393](https://github.com/isa-group/governify-service-sabius/issues/393))

- Otras issues resueltas: [#410](https://github.com/isa-group/governify-service-sabius/issues/410).

## v2.3.1
- [Notas de snapshot de esta versión](https://github.com/isa-group/governify-service-sabius-wiki/wiki/Notas-de-snapshots#1804)
- Mejoras principales:
    - Ahora se incluyen en los resultados del Informe de grupo el número de publicaciones y citas del grupo. (Issue [#316](https://github.com/isa-group/governify-service-sabius/issues/316))
    - Cambiado el menú de opciones para que quede de la siguiente forma:
	   - "Métricas básicas individuales (r01-im-basic)" ahora se llama "Informe individual (SCOPUS)"
	   - "Métrica para un grupo de investigadores (r04-gm)" ahora se llama "Informe de grupo (SCOPUS)"
	   - Si se deja el cursor encima de cada opción, aparece un tooltip que indica el indentificador del informe.
    - Se ha añadido un control sobre el error 400 que congelaba el sistema en algunos investigadores. (Issue [#368](https://github.com/isa-group/governify-service-sabius/issues/368))
    - Se ha eliminado la posibilidad de añadir o quitar a un investigador del resultado del informe. (Issue [#376](https://github.com/isa-group/governify-service-sabius/issues/376))
    - Se han validado los datos y mejorado el funcionamiento del Informe de grupo. (Issue [#378](https://github.com/isa-group/governify-service-sabius/issues/378))
    - Arreglados los informes de los departamentos "Ingeniería Mecánica y de los Materiales" e "Historia Medieval y Ciencias y Técnicas Historiográficas". (Issues [#384](https://github.com/isa-group/governify-service-sabius/issues/384) y [#382](https://github.com/isa-group/governify-service-sabius/issues/382))
    - Links añadidos para verificar los ORCIDs erróneos. (Issue [#375](https://github.com/isa-group/governify-service-sabius/issues/375))
	
- Otras issues resueltas: [#384](https://github.com/isa-group/governify-service-sabius/issues/384), [#366](https://github.com/isa-group/governify-service-sabius/issues/366).

## v2.3.0
- [Notas de snapshot de esta versión](https://github.com/isa-group/governify-service-sabius-wiki/wiki/Notas-de-snapshots#1804)

- Mejoras principales:
    - Se ha reemplazado el login social por el inicio de sesión con UVUS.
    - Se ha añadido un nuevo informe para obtener métricas sobre un departamento, grupo de investigación o grupo personalizado.
    - Ahora se incluyen en los resultados del Informe de grupo el número de publicaciones y citas del grupo. (Issue [#316](https://github.com/isa-group/governify-service-sabius/issues/316))
    - Se ha añadido un control sobre el error 400 que congelaba el sistema en algunos investigadores. (Issue [#368](https://github.com/isa-group/governify-service-sabius/issues/368))
    - Se ha eliminado la posibilidad de añadir o quitar a un investigador del resultado del informe. (Issue [#376](https://github.com/isa-group/governify-service-sabius/issues/376))
    - Se han validado los datos y eliminado el "Time Out" del Informe de grupo. (Issue [#378](https://github.com/isa-group/governify-service-sabius/issues/378))


## v2.2.2
- [Notas de snapshot de esta versión](https://github.com/isa-group/governify-service-sabius-wiki/wiki/Notas-de-snapshots#1802)
- Mejoras principales:
    - Mejoras en el mecanismo de la caché que evita el duplicado de peticiones para co-autores, por lo que los datos de cada publicación se almacenan una sola vez. (Issue [#216](https://github.com/isa-group/governify-service-sabius/issues/216) y [#212](https://github.com/isa-group/governify-service-sabius/issues/212)))
    - Nueva función añadida para añadir grupos de investigadores con un archivo CSV. (Issue [#198](https://github.com/isa-group/governify-service-sabius/issues/198))
    
- Otras issues resueltas: [#202](https://github.com/isa-group/governify-service-sabius/issues/202), [#203](https://github.com/isa-group/governify-service-sabius/issues/203), [#192](https://github.com/isa-group/governify-service-sabius/issues/192), [#208](https://github.com/isa-group/governify-service-sabius/issues/208), [#177](https://github.com/isa-group/governify-service-sabius/issues/177), [#158](https://github.com/isa-group/governify-service-sabius/issues/158), [#209](https://github.com/isa-group/governify-service-sabius/issues/209), [#204](https://github.com/isa-group/governify-service-sabius/issues/204), [#205](https://github.com/isa-group/governify-service-sabius/issues/205).


## v2.2-rcd
- [Notas de snapshot de esta versión](https://github.com/isa-group/governify-service-sabius-wiki/wiki/Notas-de-snapshots#v22rcd---17122017-12-19)
- Mejoras principales:
   - En la pantalla de carga de "Impacto normalizado y porcentaje de publicaciones en Q1 (2013-2016)", cuando se está generando el informe, aparecen los nombres de los autores que están siendo cargados en vez del ORCID. (Issue [#190](https://github.com/isa-group/governify-service-sabius/issues/190))
   - Se realiza el cálculo de PROM para "UE@I3US-Completo" de forma correcta. (Issue [#189](https://github.com/isa-group/governify-service-sabius/issues/189))
   - Se ha añadido el botón de Inicio en todos los informes. (Issue [#179](https://github.com/isa-group/governify-service-sabius/issues/179))
   - Se ha añadido el botón de Imprimir en todos los informes. (Issue [#185](https://github.com/isa-group/governify-service-sabius/issues/185))
   - Para ver los informes, ahora se pide autentificarse en el Home, se han modificado los tamaños de los elementos y otros cambios menores.
 (Issue [#191](https://github.com/isa-group/governify-service-sabius/issues/191))
   - Al final del informe MdM se ha añadido una tabla con los valores globales que se han tenido en cuenta. (Issue [#183](https://github.com/isa-group/governify-service-sabius/issues/183))
   - Los autores que cumplen los requisitos necesarios para ser Potencial Garante, están marcados en verde. (Issue [#178](https://github.com/isa-group/governify-service-sabius/issues/178))

- Otras issues resueltas: [#176](https://github.com/isa-group/governify-service-sabius/issues/176), [#184](https://github.com/isa-group/governify-service-sabius/issues/184), [#174](https://github.com/isa-group/governify-service-sabius/issues/174), [#180](https://github.com/isa-group/governify-service-sabius/issues/180), [#185](https://github.com/isa-group/governify-service-sabius/issues/185), [#186](https://github.com/isa-group/governify-service-sabius/issues/186), [#193](https://github.com/isa-group/governify-service-sabius/issues/193), [#175](https://github.com/isa-group/governify-service-sabius/issues/175), [#182](https://github.com/isa-group/governify-service-sabius/issues/182)

# v2.2.1
- Mejoras principales:
   - Si el autor no tiene el ORCID asociado en Scopus y es uno de los grupos que aparecen para seleccionar, la app lo buscará por authorId. (Issue [#173](https://github.com/isa-group/governify-service-sabius/issues/173))
   - Añadidos enlaces de informes en la página principal y cambios menores. (Issue [#171](https://github.com/isa-group/governify-service-sabius/issues/171))
   - Primera versión del informe Maria de Maeztu. (Issue [#168](https://github.com/isa-group/governify-service-sabius/issues/168))
   -  publications.data.sabius-alpha ahora permite realizar peticiones con o sin caché. (Issue [#172](https://github.com/isa-group/governify-service-sabius/issues/172))

# v2.1.1
- Mejoras principales:
   - Se ha creado una API que hace de proxy de la api de datos. Además se ha añadido una cache donde se almacenan las consultas ya realizadas, por lo que se evitan llamadas a la api elsevier. De esta manera, las peticiones que ya se han realizado anteriormente, se muestran de forma más rápida a como se hacían anteriormente, por lo que el tiempo de espera es mucho menor. (Issue [#163](https://github.com/isa-group/governify-service-sabius/issues/163))
   - El grupo UE@I3US ya se muestra correctamente. (Issue [#106](https://github.com/isa-group/governify-service-sabius/issues/106))
   - El ORCID de los investigadores que no aparecen en la base de datos SCOPUS ahora sí se muestra. (Issue [#165](https://github.com/isa-group/governify-service-sabius/issues/165))
   - El campo "PROM set" ahora realiza los cálculos de forma correcta.
- Otras issues resueltas:  [#166](https://github.com/isa-group/governify-service-sabius/issues/166)