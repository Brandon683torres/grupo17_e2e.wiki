Se utilizaron las 3 estrategias para generación de datos aprendidas en el curso:

**- **Aleatoria** **- Utilizando la libreria Faker en donde se utilizaron diversas funciones para generar datos como correos, contraseñas, urls, etc.

La técnica aleatoria con Faker se refiere al uso de la biblioteca Faker para generar datos aleatorios que simulan escenarios del mundo real. Esto es muy útil en pruebas de software porque permite evaluar cómo se comporta una aplicación con datos variados y realistas. 

Se utilizó Faker la cual se utiliza como una biblioteca que genera datos falsos, como nombres, direcciones, correos electrónicos, números de teléfono, y muchos otros tipos de datos.

**- Apriori** - Utilizando datapools tipo .JSON construidos con Mockaroo 

La técnica aleatoria a priori con Mockaroo implica la creación de datos de prueba basados en configuraciones y conocimientos previos, antes de ejecutar pruebas. Mockaroo permite generar datos ficticios personalizados que se alinean con las necesidades específicas de las pruebas.

Mediante la tecnica a priori con Mockaroo pudimos  generar datos falsos realistas en formato JSON básicamente. La técnica a priori con Mockaroo se basa en definir de antemano las estructuras y tipos de datos necesarios para realizar las pruebas de Ghost.

Pueden observarse consultado cada archivo:

/11/2024  06:41 p. m.           173.892 MOCK_DATA_IMAGENES.json

21/11/2024  06:22 p. m.            27.516 MOCK_DATA_LARGA.json

23/11/2024  01:06 a. m.            68.703 MOCK_DATA_MEMBERS.json

21/11/2024  08:40 p. m.                84 MOCK_DATA_ORDER1.json

21/11/2024  08:52 p. m.               169 MOCK_DATA_ORDER2.json

23/11/2024  10:42 a. m.               138 MOCK_DATA_ORDER3.json

21/11/2024  07:16 p. m.            45.265 MOCK_DATA_PAGE1.json

21/11/2024  07:42 p. m.            17.000 MOCK_DATA_PAGE2.json

21/11/2024  07:48 p. m.           170.894 MOCK_DATA_PAGE3.json

21/11/2024  07:16 p. m.            45.265 MOCK_DATA_POST1.json

21/11/2024  07:42 p. m.            17.000 MOCK_DATA_POST2.json

21/11/2024  07:48 p. m.           170.894 MOCK_DATA_POST3.json

23/11/2024  03:43 p. m.           947.962 MOCK_DATA_TAGS.json

21/11/2024  08:12 p. m.           130.882 MOCK_DATA_URL.json

21/11/2024  07:40 a. m.            12.401 MOCK_DATA_USER_PASSWORD.json

**- **Pseudo Aleatorias** ** - Construidas con Mockaroo y generando esquemas dinámicos de consulta vía URL . Todas las pruebas que contienen la palabra "pseudo" pueden consultarse y revisar la URL utilizada internamente para el llamado dinámico al sitio Mockaroo.

**Reporte de incidencias**
Se utilizó el producto JIRA para registar las 10 incidencias solicitadas que pueden consultar a través del siguiente link público:

https://uniandes-team-coco.atlassian.net/jira/software/c/projects/GHOSTANDES/issues?jql=project%20%3D%20%22GHOSTANDES%22%20ORDER%20BY%20created%20DESC

Quedaron registradas con los identificadores: GHOSTANDES-12 al GHOSTANDES-21