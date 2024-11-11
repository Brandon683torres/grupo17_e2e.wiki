# Funcionalidades
1. Administración de Post
2. Administración de Páginas
3. Administración de Tags
4. Administración de Suscriptores
5. Configuraciones generales

# Escenarios de prueba
1.	Creación de Post
2.	Edición de Post existente
3.	Eliminación de Post existente
4.	Schedule de Post existente
5.	Cambio de Excerpt en Post
6.	Ordenar Post por Hora
7.	Filtrar Post por Tag
8.	Creación de Página
9.	Actualización de Página existente
10.	Eliminar Página existente
11.	Creación de Tag
12.	Modificación de Tag existente
13.	Actualización de Tag existente
14.	Actualización de Banner - defectuoso
15.	Actualización de Filtro
16.	Creación de Miembro
17.	Eliminación de Miembro existente
18.	Actualización de Miembro existente
19.	Exportar Miembros
20.	Filtrar Miembros
 
18. Crear una página con un vínculo a un video en YouTube y asignarle un Tag de Música
19. Editar una página ya publicada y actualizar su contenido con un Post
20. Despublicar una página y eliminarla
21. Crear una página y programar su publicación para el día siguiente
22. Cambiar el color del sitio

## Pros de Cypress

1.	Instalación y configuración fácil

        Cypress se instala rápidamente usando npm, y su configuración es relativamente simple.

2.	Desarrollo y depuración en tiempo real

	Cypress tiene una buena integración con un dashboard interactivo y permite ver los resultados de las pruebas en tiempo real. 

3.	Pruebas rápidas

	Las pruebas son rápidas en comparación con otras herramientas de automatización, como Selenium, porque se ejecuta directamente en el navegador y no en un servidor remoto.

4.	Arquitectura moderna

	Está diseñado específicamente para pruebas de front-end modernas y soporta pruebas de unidades, integración y end-to-end (E2E). 

5.	Pruebas asíncronas simplificadas
	Maneja la sincronización de manera eficiente gracias a su arquitectura basada en promesas. No tienes que preocuparte por esperar que se resuelvan 
las acciones o las respuestas de la API, lo que reduce la complejidad del código de prueba.

6.	Captura automática de pantalla y grabación de videos

	Cypress tiene funciones incorporadas para capturar automáticamente capturas de pantalla y videos de las pruebas fallidas, lo cual es muy útil para la depuración y para compartir resultados con el equipo.

7.	Buen soporte de la comunidad y documentación

8.	La documentación oficial de Cypress es muy completa y abundante.

## Contras de Cypress

1.	Limitado a aplicaciones basadas en navegador

	Cypress solo soporta navegadores (principalmente Chrome, Edge, y Firefox). Si se necesita hacer pruebas en aplicaciones móviles nativas o en aplicaciones de escritorio, Cypress no es la mejor opción.

2.	No es ideal para pruebas de rendimiento

	Aunque Cypress es excelente para pruebas funcionales y de integración, no está diseñado para pruebas de rendimiento (como pruebas de carga o estrés), por lo que necesitarías combinarlo con otras herramientas como JMeter u otros.

3.	Restricciones en la simulación de dispositivos móviles

	Aunque puedes simular ciertos tamaños de pantalla para probar la adaptación de tu aplicación en dispositivos móviles, el control sobre el entorno móvil no es tan robusto como en herramientas como Appium. Cypress no es tan completo para pruebas en dispositivos móviles reales.
	
4.	Puede ser más pesado para pruebas simples

	La herramienta puede ser un poco "pesada" en comparación con soluciones más ligeras o simples como para pruebas unitarias.
	
5.	Dependencia del entorno local

	Aunque Cypress ofrece un rendimiento increíble al ejecutarse directamente en el navegador, la herramienta depende de estar corriendo en el entorno local y no permite el control remoto como otros sistemas basados en WebDriver (como Selenium). Esto puede ser una limitación para equipos distribuidos que no tienen acceso directo a las máquinas locales.

## Pros de Kraken Testing

1.	Basado en JavaScript (Node.js)

	Kraken está basado en JavaScript y se ejecuta dentro de un entorno Node.js, lo que facilita su integración en proyectos que ya utilizan JavaScript para el desarrollo y el testing. 

2.	Facilidad de instalación

	Al estar basado en Node.js, Kraken se puede instalar fácilmente utilizando npm, el gestor de paquetes de Node.js. Esto lo hace accesible para desarrolladores familiarizados con el entorno de Node.js, sin necesidad de configuraciones complejas.

3.	Simulación de interacciones de usuarios

	Kraken es capaz de simular de manera eficiente interacciones de usuario en aplicaciones web, incluyendo clics, desplazamiento, y entradas en formularios. Esto lo convierte en una herramienta útil para realizar pruebas end-to-end (E2E).

4.	Integración con Gherkin

	Kraken se integra con lógica Gherkin y permite la especificación de alto nivel en los casos de prueba.

5.	Ecosistema de Node.js

	Al estar basado en Node.js, Kraken puede aprovechar el ecosistema de bibliotecas y herramientas disponibles para Node.

##	Contras de Kraken Testing

1.	Comunidad pequeña – documentación difícil

	Kraken no es tan popular como otras herramientas de testing, como Cypress o Selenium. Esto significa que la comunidad de soporte es más pequeña, lo que puede dificultar encontrar respuestas rápidas a problemas o ejemplos de código.

2.	Documentación limitada

	La documentación de Kraken, aunque está disponible, no es tan extensa o detallada como la de otras herramientas más populares. 
	
3.	Dependencia de Node.js

	Kraken está diseñado para trabajar con Node.js, lo que significa que no es una opción viable para proyectos que no estén basados en JavaScript/Node
	
4.	No tan robusto como otras herramientas 

	Aunque Kraken es capaz de hacer pruebas automáticas, su funcionalidad no es tan rica o completa como la de herramientas más establecidas como Selenium o Cypress, que cuentan con soporte más avanzado para casos complejos y una mayor compatibilidad con diferentes navegadores y plataformas.
	
5.	Configuración más compleja 

	En Kraken la configuración y mantenimiento de los tests puede volverse complicado.

