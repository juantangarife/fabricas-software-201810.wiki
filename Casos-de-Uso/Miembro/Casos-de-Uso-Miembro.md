Se identificaron los siguientes casos de uso para los miembros de las comunidades de Comrueda

![Casos de uso del administrador](imagenes/CasosDeUsoMiembro.png)

### Buscar miembro

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Buscar miembro</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Santiago Cabrera</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>23/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El sistema debe permitir buscar sobre la lista de miembros de la comunidad.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Miembros de una comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>La comunidad se encuentra establecida,</p>
            <p>El usuario se encuentra autenticado en el sistema,</p>
            <p>El usuario acabó de seguir el flujo del caso de uso de listar miembros.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El usuario hace click en el campo de texto de búsqueda al inicio del listado de miembros,</li>
                <li>El usuario escribe un query dentro del campo de texto,</li>
                <li>El usuario oprime enter o el ícono de lupa,</li>
                <li>El sistema modifica la lista de miembros para que solo se encuentren los que coinciden con el query.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Listar Miembros

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Listar miembros</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Santiago Cabrera</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>23/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>Un miembro deberá poder ver en forma de lista otros miembros de la comunidad.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Miembros de una comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>La comunidad está establecida,</p> 
            <p>El usuario se encuentra autenticado en el sistema.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El usuario hace click en el botón/sección de miembros,</li>
                <li>El sistema debe mostrar un listado con todos los miembros de la comunidad,</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Ver anuncios

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Ver anuncios</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Santiago Cabrera</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>23/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El sistema debe permitir visualizar los anuncios de la comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Miembros de una comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>La comunidad se encuentra establecida,</p>
            <p>El usuario se encuentra autenticado en el sistema.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El usuario entra a la página principal,</li>
                <li>El sistema debe permitir visualizar en forma de listado todos los anuncios de la comunidad.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Publicar anuncio

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Publicar anuncio</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Santiago Cabrera</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>24/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El sistema debe permitir a un usuario publicar un anuncio en la comunidad.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Miembros de una comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>La comunidad se encuentra establecida,</p>
            <p>El usuario se encuentra autenticado,</p>
            <p>El usuario acabó de realizar el flujo de ver anuncios.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El usuario hace click en campo de texto de publicar anuncio,</li>
                <li>El usuario escribe anuncio en el campo de texto,</li>
                <li>El usuario hace click en botón de publicar anuncio,</li>
                <li>El anuncio deberá aparece en el listado de anuncios de la comunidad.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Comprar producto (opcional)

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Comprar producto</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Santiago Cabrera</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>24/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El usuario podrá comprar un producto del listado de productos disponibles para la comunidad.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Miembros de una comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>La comunidad se encuentra establecida,</p>
            <p>El usuario se encuentra autenticado en el sistema,</p>
            <p>El usuario acabó de realizar el caso de uso de listar productos</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El usuario hace click en el botón comprar de un producto,</li>
                <li>El sistema despliega un formulario donde se le solicitará lo siguiente:</li>
                <ul>
                    <li>Número de tarjeta de crédito,</li>
                    <li>Código de seguridad de la tarjeta,</li>
                    <li>Nombre que aparece en la tarjeta.</li>
                </ul>
                <li>El sistema validará la información y notificará al usuario si es válida o no la compra,</li>
                <li>Si la compra fue exitosa, se debe reducir en una unidad el número de unidades disponibles del producto,</li>
                <li>Se debe realizar el caso de uso de listar productos.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Listar productos (opcional)

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Listar productos</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Santiago Cabrera</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>24/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El sistema debe permitir listar productos disponibles para la comunidad para comprar.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Miembros de una comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>La comunidad se encuentra establecida,</p>
            <p>El usuario se encuentra autenticado.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El usuario hace click en el botón/sección de productos,</li>
                <li>Se debe mostrar el listado de productos disponibles para la comunidad.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Agregar producto (opcional)

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Agregar producto</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Santiago Cabrera</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>24/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El sistema debe permitir agregar un producto al listado de productos disponibles para la comunidad.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Miembros de una comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>La comunidad debe estar establecida,</p>
            <p>El usuario debe estar autenticado en el sistema,</p>
            <p>El usuario debe haber acabado de hacer el caso de uso de listar productos.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El usuario hace click en el botón de agregar producto,</li>
                <li>El usuario llena un formulario con la siguiente información:</li>
                <ul>
                    <li>Nombre del producto,</li>
                    <li>Descripción,</li>
                    <li>Unidades disponibles,</li>
                    <li>Precio.</li>
                </ul>
                <li>El producto es agregado a la lista de productos,</li>
                <li>Se hace el caso de uso de listar productos.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Ver próximo foros (opcional)

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Ver próximos foros</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Santiago Cabrera</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>24/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El sistema debe permitir ver los próximos foros que se realizarán</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Miembros de una comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>La comunidad debe estar establecida,</p>
            <p>El usuario se encuentra autenticado en el sistema.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El usuario hace click en el botón/sección de eventos,</li>
                <li>El usuario hace click en el botón/sección de foros,</li>
                <li>El sistema debe mostrar en orden cronológico los foros siguientes a ocurrir.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Ver próximos encuentros

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Ver próximos encuentros</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Santiago Cabrera</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>24/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El sistema debe permitir ver los próximos encuentros que se realizarán</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Miembros de una comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>La comunidad debe estar establecida,</p>
            <p>El usuario se encuentra autenticado en el sistema.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El usuario hace click en el botón/sección de eventos,</li>
                <li>El usuario hace click en el botón/sección de encuentros,</li>
                <li>El sistema debe mostrar en orden cronológico los encuentros siguientes a ocurrir.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Ver próximas salidas (opcional)

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Ver próximas salidas</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Santiago Cabrera</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>24/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El sistema debe permitir ver las próximas salidas que se realizarán</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Miembros de una comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>La comunidad debe estar establecida,</p>
            <p>El usuario se encuentra autenticado en el sistema.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El usuario hace click en el botón/sección de eventos,</li>
                <li>El usuario hace click en el botón/sección de salidas,</li>
                <li>El sistema debe mostrar en orden cronológico las salidas siguientes a ocurrir.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>

### Ver próximas lugares de interés (opcional)

<table>
    <tr>
        <td><b>Nombre</b></td>
        <td>Ver lugares de interés</td>
    </tr>
    <tr>
        <td><b>Autor</b></td>
        <td>Santiago Cabrera</td>
    </tr>
    <tr>
        <td><b>Fecha</b></td>
        <td>24/04/2018</td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Descripción</b></p>
            <p>El sistema debe permitir ver lugares de interés desde cualquier vista de eventos</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Actores</b></p>
            <p>Miembros de una comunidad</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Precondiciones</b></p>
            <p>La comunidad debe estar establecida,</p>
            <p>El usuario se encuentra autenticado en el sistema.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo normal</b></p>
            <ul>
                <li>El usuario hace click en el botón/sección de eventos,</li>
                <li>El usuario hace click en el botón/sección de foros/encuentros/salidas,</li>
                <li>El usuario hace click en el botón/sección de lugares de interés,</li>
                <li>El sistema debe mostrar en orden de relevancia lugares de interés a visitar en la ciudad en la que se encuentra el usuario.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <p><b>Flujo alternativo</b></p>
        </td>
    </tr>
</table>