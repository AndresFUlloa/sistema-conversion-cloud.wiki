### 1. Breve descripción de la APP

La aplicación es una plataforma gratuita en la que los usuarios pueden subir diferentes formatos multimedia de archivos y cambiarles su formato o realizar procesos de compresión. El backend de la aplicación es responsable de procesar las solicitudes realizadas por los usuarios, cambiar el formato o comprimir los archivos multimedia subidos y devolver los resultados al usuario. Para garantizar la escalabilidad de la aplicación, hemos utilizado REST y procesamiento asíncrono en background en el desarrollo del backend. Además, hemos diseñado escenarios de prueba y ejecutado pruebas de estrés para dimensionar la capacidad del backend y su infraestructura de soporte.
El objetivo es proporcionar una plataforma web escalable y eficiente que permita a los usuarios realizar fácilmente cambios en sus archivos multimedia.

### 2. Arquitectura

#### Vista Funcional

<table>
	<thead>
		<tr>
			<th><b>Proyecto<b></th>
			<th>Compresión de archivos</th>
			<th><b>ID 001</b></th>
			<th>VC-001</th>
			<th><b>Elaboración</b></th>
			<th>Grupo 1</th>
			<th><b>Versión</b></th>
			<th>1.0</th>
                        <th>Convención</th>
		</tr>
		<tr>
			<th>Vista</th>
			<th colspan="2">Funcional</th>
			<th>Modelo</th>
			<th colspan="4">Datos</th>
                        <th>UML</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td colspan="8"><img src="https://user-images.githubusercontent.com/111321436/232342543-86520fb0-5e74-4f7d-8ee6-44fce1a41219.png" alt="Diagrama de Clases"></td>
                        <td>Se identifican los bloques del modelo de datos de la aplicación</td>
		<tr>
	</tbody>
</table>

#### Vista Funcional - (Estilo Microservicios)

<table>
	<thead>
		<tr>
			<th><b>Proyecto<b></th>
			<th>Compresión de archivos</th>
			<th><b>ID 001</b></th>
			<th>VC-001</th>
			<th><b>Elaboración</b></th>
			<th>Grupo 1</th>
			<th><b>Versión</b></th>
			<th>1.0</th>
			<th>Convención</th>
		</tr>
		<tr>
			<th>Vista</th>
			<th colspan="2">Funcional</th>
			<th>Modelo</th>
			<th colspan="4">Componentes</th>
			<th>UML</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th colspan="8">
                             <img src="https://user-images.githubusercontent.com/111321436/232343261-537e7762-b608-45e6-813c-5a03072ab335.png" alt="Diagrama Microservicios">
                        </th>
			<th>Las conexiones son asincronicas</th>
		<tr>
	</tbody>
</table>

#### Vista de Despliegue

<table>
	<thead>
		<tr>
			<th><b>Proyecto<b></th>
			<th>Compresión de archivos</th>
			<th><b>ID 001</b></th>
			<th>VC-001</th>
			<th><b>Elaboración</b></th>
			<th>Grupo 1</th>
			<th><b>Versión</b></th>
			<th>1.0</th>
			<th>Convención</th>
		</tr>
		<tr>
			<th>Vista</th>
			<th colspan="2">Despliegue</th>
			<th>Modelo</th>
			<th colspan="4">Despliegue</th>
			<th>UML</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th colspan="8"><img src="https://user-images.githubusercontent.com/111321436/232343469-a6481e72-1106-4242-bb09-cfe772d7a241.png" alt="Diagrama despliegue"></th>
			<th></th>
		<tr>
	</tbody>
</table>