## Tipo de contenido.

~~Cada solicitud al web service debe llevar los encabezados del tipo de contenido aceptado, el cual sera:~~


~~Accept-content: application/conaculta+xml~~

## Obtener las actividades de un periodo.

**Uri:** `/api/activities/{from?}/{until?}`

**Descripción**:

Regresa un lista de actividades desde la fecha **from** hasta la fecha **until**. Ambos parámetros son opcionales. Si ninguno es dado se entregarán las actividades del mes actual. Sí solo una es dada, la fecha **until** será la fecha actual.

El formato de las fechas es **yyyy-mm-dd**. Ejemplo **2015-01-27**.

**Notas**: los nodos `HORARIOS_ADICIONALES`, `PRECIOS` Y `DESCUENTOS` Siempre regresarán vacío. Porque me da flojera implementarlos.

**Respuesta**:

El siguiente XML es un ejemplo de la respuesta del webservies con las actividades actuales de la Filmoteca.

```xml
<actividades>
    <actividad>
    	<!-- El id del sistema de FILMOTECA de la UNAM -->
        <ID_ACT_UNAM>32415</ID_ACT_UNAM>
        <!-- Título de la actividad -->
        <TITULO_PROGRAMA_ACT>Monsieur Verdoux.</TITULO_PROGRAMA_ACT>
        <!-- Subtitulo o título del ciclo al que pertenece -->
        <SUBTITULO_ACT>-</SUBTITULO_ACT>
        <ID_ORGANIZA_UNAM>414</ID_ORGANIZA_UNAM>
        <ORGANIZA_UNAM>Filmoteca UNAM</ORGANIZA_UNAM>
        <!-- El id del recinto dentro sistema de FILMOTECA de la UNAM -->
        <ID_RECINTO_UNAM>15</ID_RECINTO_UNAM>
        <!-- El nombre del recinto dentro sistema de FILMOTECA de la UNAM  -->
        <RECINTO_UNAM>Sala José Revueltas, CCU</RECINTO_UNAM>
        <AUTOR_ACT>-</AUTOR_ACT>
        <DIRECTOR_ACT>-</DIRECTOR_ACT>
        <REPARTO_ACT>-</REPARTO_ACT>
        <URL_ACT>-</URL_ACT>
        <TIPO_PUBLICO>GENERAL</TIPO_PUBLICO>
        <!-- Informes relacionados con la actividad como teléfonos, contactos, redes, etc. -->
        <INFORMES_ACT/>
        <FECHA_HORA>2015-06-09, 2015-06-09, 0100000, 20:00:00, 22:50:00|2015-06-11, 2015-06-11, 0001000, 20:00:00, 22:50:00|2015-06-14, 2015-06-14, 0000001, 17:00:00, 19:50:00</FECHA_HORA> 
		<!-- Este nodo se compone de los horarios separados por un pipe “|”, con el siguiente orden: Fecha inicial, Fecha final, días en los que se llevara a cabo (LMMJVSD), Horario Inicial, Horario Final, se ponen tantos horarios diferentes se tenga todos separados por el pipe “|”-->
		<!-- Si se tiene más de un horario en la misma fecha, se pondría el horario inicial y el horario final -->
        <HORARIOS_ADICIONALES>20:00-22:50, 23:00-24:00|20:00-22:50|17:00-19:50</HORARIOS_ADICIONALES>
        <!-- Este nodo se compone de los precios separados por un pipe “|”, en este caso como son dos horarios en el nodo anterior se considera que puede tener tres precios independientes aunque para este caso solo tenga uno, si es entrada libre se pone la palabra “Libre" -->
        <PRECIOS>||650,500,400,250,150</PRECIOS>
        <!-- Este nodo se compone de los descuentos separados por un pipe “|”, en este caso como son dos horarios se considera que puede tener tres descuentos independientes aunque para este caso solo tenga uno -->
        <DESCUENTOS>||</DESCUENTOS>
        <!-- Este nodo se compone de los comentarios separados por un pipe “|”, en este caso como son dos horarios se considera que puede tener dos comentarios independientes aunque para este caso solo tenga uno -->
        <COMENTARIOS>||Luneta 1~Luneta 2~Anfiteatro bajo~Anfiteatro alto~Galería</COMENTARIOS>
        <!-- Siempre debe de tener una categoría, que por la información que se está presentando será siempre Cine, sin embargo se consideran otros temas -->
        <TEMA>Cine</TEMA>
        <!-- Aquí se debe de tener la imagen muestra de la actividad(.gif, .jpg, .png), la cual debe de medir al menos 600px X 480px, puede ser más grande esto como medida recomendada. La ruta seria absoluta (Ej. http://www.filomteca/imagnes/muestra.jpg) -->
        <IMG_MUESTRA_ACT>-</IMG_MUESTRA_ACT>
        <!-- Es una imagen que se obtiene de la anterior y que nos sirve para otras secciones la cual debe medir 155px X 200px, -->
        <IMG_THUMB_ACT>-</IMG_THUMB_ACT>
        <!-- Si la actividad es cancelada por alguna razón el valor debería ser “S” -->
		<CANCELADO_ACT>N</CANCELADO_ACT>
		<!-- Si la actividad es cancelada se requiere una breve explicación de las razones. -->
        <CANCELADO_RAZONES_ACT>-</CANCELADO_RAZONES_ACT>
        <!--Reseña de la actividad -->
     	<RESENA_COMPLETA_ACT>
            <p style="text-align: justify;"><strong>Dir.</strong> Charles Chaplin | EUA | 1947 | 124 min. | 35 mm | <strong>Gui&oacute;n</strong>: Charles Chaplin (Idea original: Orson Welles). <strong>M&uacute;sica</strong>: Charles Chaplin. <strong>Fotograf&iacute;a</strong>: Rollie Totheroh, Curt Courant, Wallace Chewing. <strong>Reparto</strong>: Charles Chaplin, Martha Raye, Marilyn Nash, Isobel Elsom, Robert Lewis, Mady Correll, Allison Rodell, Arthur Hohl. Productora: United Artists. (FILMAFFINITY).</p>
        </RESENA_COMPLETA_ACT>
    </actividad>
</actividades>

```

## Obtener salas.
**Descripción**: Recupera un sala con el `{id}` dado.

**Uri**: `/api/auditorims/{id}`

**Parametros**: 
  `{id}` de la sala.

**Respuesta**

```xml
<recinto>
    <ID_RECINTO_UNAM>2</ID_RECINTO_UNAM>
    <RECINTO_UNAM>Sharon Wesker</RECINTO_UNAM>
    <UBICACION>Una dirección haci aun lugar muy muy lejano.</UBICACION>
    <CAPACIDAD>-0</CAPACIDAD>
    <TELEFONO>21579919, 20407979</TELEFONO>
    <EXTENSION/>
    <CORREO/>
    <ACTIVO>S</ACTIVO>
</recinto>
```
## Obtener los recintos

**Descripción**: Recupera todas las salas (recinto). Por el momento no hay ningún filtro ni paginación debido a que la número de salas es muy pequeño.

**Uri:** `/api/auditoriums`


**Respuesta**:

```xml
<recintos>
    <recinto>
    <ID_RECINTO_UNAM>1</ID_RECINTO_UNAM>
    <RECINTO_UNAM>Olivera Olivera</RECINTO_UNAM>
    <UBICACION>Una dirección haci aun lugar muy muy lejano.</UBICACION>
    <CAPACIDAD>-0</CAPACIDAD>
    <TELEFONO>21579919, 20407979</TELEFONO>
    <EXTENSION/>
    <CORREO/>
    <ACTIVO>S</ACTIVO>
</recinto>
```