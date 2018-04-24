Se identificaron los siguientes casos de uso para el usuario administrador de Comrueda

![Casos de uso del administrador](imagenes/CasosDeUsoAdministrador.png)

### Agregar miembro

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Agregar miembro</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Camilo Tangarife</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>23/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El administradaor de la plataforma desea agregar nuevos miembros a su comunidad de ciclistas</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Administrador de la comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>El administrador esta logueado en la plataforma</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El administrador da click en el botón "Agregar miembro" de la interfaz de administración de la comunidad</li>
                <li>
                    Se muestra el formulario con los datos que debe ingresar el administrador para crear al nuevo miembro:
                    <ul>
                        <li>Correo electrónico</li>
                        <li>Nombre</li>
                        <li>Contraseña temporal</li>
                        <li>Fecha de nacimiento</li>
                    </ul>
                </li>
                <li>El administrador ingresa la información solicitada</li>
                <li>El sistema valida que no exista un miembro con el mismo correo electrónico y que haya ingresado toda la información de creación:
                    <ul>
                        <li>Si no es así, el sistema le avisa al usuario que no se agregó el nuevo miembro porque el correo electrónico ingresado ya existe o porque faltan datos por ingresar</li>
                        <li>De lo contrario, el sistema le notifica al administrador que el nuevo miembro fue creado satisfactoriamente</li>
                    </ul>
                </li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Eliminar miembro

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Eliminar miembro</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Camilo Tangarife</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>23/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El administrador de la plataforma desea eliminar miembros cuando estos ya no deseen pertenecer a la comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Administrador de la comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <ul>
                <li>El administrador esta logueado en la plataforma</li>
                <li>El administrador esta en la pantalla del perfil del miembro que desea eliminar</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El administrador da click en el botón de "Eliminar" en la pantalla del perfil del miembro de la comunidad</li>
                <li>El sistema notifica que el miembro fue eliminado satisfactoriamente</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Buscar miembro

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Buscar miembro</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Camilo Tangarife</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>23/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El administrador desea buscar miembros de su comunidad por nombre y/o correo electrónico, y ver la información de su perfil</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Administrador de la comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>El administrador esta logueado en la plataforma</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El administrador da clck en la opción de "Ver miembros de la comunidad"</li>
                <li>Se muestra una pantalla donde se listan los miembros de la comunidad en orden alfabético y hay una barra de búsqueda</li>
                <li>El administrador ingresa el correo electrónico o el nombre del miembro que desea buscar</li>
                <li>El sistema filtra la lista con el parámetro de búsqueda, mostrando solo los miembros que coinciden</li>
                <li>Si no la búsqueda no arroja ningún resultado, el sistema le notifica al administrador</li>
                <li>Al encontrar al miembro buscado, el administrador puede ver el perfil del miembro de la comunindad</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Listar miembros

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Listar miembros</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Camilo Tangarife</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>23/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El administrador desea ver la lista de los miembros de su comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Administrador de la comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>El administrador esta logueado en la plataforma</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El administrador da clck en la opción de "Ver miembros de la comunidad"</li>
                <li>Se muestra una pantalla donde se listan los miembros de la comunidad en orden alfabético y hay una barra de búsqueda</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Actualizar perfil de la comunidad

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Actualizar perfil de la comunidad</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Camilo Tangarife</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>23/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El administrador desea actualizar el nombre y/o imagen de la comunidad, en caso de que estos lleguen a cambiar</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Administrador de la comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>El administrador esta logueado en la plataforma</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El administrador da click en el botón de "Actualizar perfil de la comunidad"</li>
                <li>Se muestra una pantalla con el nombre y la imagen actual de la comunida</li>
                <li>El administrador ingresa el nuevo nombre y/o la nueva imagen de la comunidad</li>
                <li>El sistema notifica que los cambios se guardaron exitosamente</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Crear salida (opcional)

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Crear salida</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Camilo Tangarife</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>23/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El administrador debe poder crear eventos tipo salida en su comunidad, para que los miembros puedan ir a lugares nuevos en bicicleta, mejorar su estado físico y conocer a los demás miembros de la comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Administrador de la comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>El administrador esta logueado en la plataforma</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El administrador da click en el botón "Crear salida"</li>
                <li>
                    Se muestra una pantalla con los datos que se deben ingresar para crear la salida 
                    <ul>
                        <li>Nombre</li>
                        <li>Descripción</li>
                        <li>Fecha</li>
                        <li>Punto de encuentro</li>
                        <li>Destino</li>
                        <li>Fecha de finalización</li>                   
                    </ul>
                </li>
                <li>
                    El sistema valida que se hayan ingresado los datos correctamente
                    <ul>
                        <li>Si es así, el sistema notifica que la salida se creó exitosamente</li>
                        <li>De lo contrario, el sistema notifica que se produjo un error con los datos ingresados y que la salida no fue creada</li>
                    </ul>
                </li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Crear foro (opcional)

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Crear foro</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Camilo Tangarife</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>23/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El administrador desea crear foros en la comunidad de temas te interés para los miembros de la comunidad, para que estos puedan interactuar y se generen debates que aumenten los conocimientos de todos y se fortalezca la unión de la comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Administrador de la comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>El administrador esta logueado en la plataforma</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El administrador da click en el botón "Crear foro"</li>
                <li>
                    Se muestra una pantalla con los datos que se deben ingresar para crear el foro 
                    <ul>
                        <li>Nombre</li>
                        <li>Descripción</li>
                        <li>Fecha</li>
                        <li>Tema del foro</li>
                    </ul>
                </li>
                <li>
                    El sistema valida que se hayan ingresado los datos correctamente
                    <ul>
                        <li>Si es así, el sistema notifica que el foro se creó exitosamente</li>
                        <li>De lo contrario, el sistema notifica que se produjo un error con los datos ingresados y que el foro no fue creado</li>
                    </ul>
                </li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Crear encuentro

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Crear encuentro</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Camilo Tangarife</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>23/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El administrador desea crear encuentros de la comunidad, para que los miembros puedan relacionarse entre ellos y conocer nuevas personas que compartan sus intereses</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Administrador de la comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>El administrador esta logueado en la plataforma</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El administrador da click en el botón "Crear encuentro"</li>
                <li>
                    Se muestra una pantalla con los datos que se deben ingresar para crear la salida 
                    <ul>
                        <li>Nombre</li>
                        <li>Descripción</li>
                        <li>Fecha</li>    
                        <li>Dirección</li>               
                    </ul>
                </li>
                <li>
                    El sistema valida que se hayan ingresado los datos correctamente
                    <ul>
                        <li>Si es así, el sistema notifica que el encuentro se creó exitosamente</li>
                        <li>De lo contrario, el sistema notifica que se produjo un error con los datos ingresados y que el encuentro no fue creado</li>
                    </ul>
                </li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Agregar lugar de interés (opcional)

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Agregar lugar de interés</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Camilo Tangarife</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>23/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>Luego de haber creado un evento, el administrador debe poder asociarle lugares de interés relacionados, para que los miembros de la comunidad puedan tener una experiencia más enriquecedora del evento</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Administrador de la comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <ul>
                <li>El administrador esta logueado en la plataforma</li>
                <li>El administrador esta en la página del detalle del evento al que le va a asociar el lugar de interés</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El administrador ingresa el nuevo lugar de interés en la sección de "Lugares de interés"</li>
                <li>El administrador da click en el botón de "Agregar lugar de interés"</li>
                <li>
                    Se muestra una pantalla con los datos que se deben ingresar para crear el lugar de interés en el evento:
                    <ul>
                        <li>Nombre</li>
                        <li>Dirección</li>
                        <li>Tipo</li>
                    </ul>
                </li>
                <li>
                    Si validan los datos ingresados
                    <ul>
                        <li>Si hay algún problema con la validación de los datos ingresados se le informa al adminsitrador y se le notifica que el lugar de interés no fue creado</li>
                        <li>De lo contrario se le notifica al administrador que el lugar de interés se creó exitosamente</li>
                    </ul>
                </li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>