# Funcionalidades
1. Administración de Post
2. Administración de Páginas
3. Administración de Tags
4. Administración de Suscriptores
5. Configuraciones generales

# Escenarios de prueba
1. 
2. 
3. 
4. 
5. 
6. 
7. 
8. 
9. 
10. 
11. 
12. 
13. 
14. 
15. 
16. 
17. 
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
