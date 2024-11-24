Se utilizaron las 3 estrategias para generación de datos aprendidas en el curso:

**Aleatoria** - Utilizando la libreria Faker en donde se utilizaron diversas funciones para generar datos como correos, contraseñas, urls, etc.

La técnica aleatoria con Faker se refiere al uso de la biblioteca Faker para generar datos aleatorios que simulan escenarios del mundo real. Esto es muy útil en pruebas de software porque permite evaluar cómo se comporta una aplicación con datos variados y realistas. 

Se utilizó Faker la cual se utiliza como una biblioteca que genera datos falsos, como nombres, direcciones, correos electrónicos, números de teléfono, y muchos otros tipos de datos.

**Apriori** - Utilizando datapools tipo .JSON construidos con Mockaroo 

La técnica aleatoria a priori con Mockaroo implica la creación de datos de prueba basados en configuraciones y conocimientos previos, antes de ejecutar pruebas. Mockaroo permite generar datos ficticios personalizados que se alinean con las necesidades específicas de las pruebas.

Mediante la tecnica a priori con Mockaroo pudimos  generar datos falsos realistas en formato JSON básicamente. La técnica a priori con Mockaroo se basa en definir de antemano las estructuras y tipos de datos necesarios para realizar las pruebas de Ghost.

Pueden observarse consultado cada archivo:

MOCK_DATA_IMAGENES.json  // Usado en diversos escenarios de pruebas

MOCK_DATA_LARGA.json // Usado en diversos escenarios de pruebas

MOCK_DATA_MEMBERS.json // Usado en diversos escenarios de pruebas Miembros

MOCK_DATA_ORDER1.json // Usado en escenarios de criterios de ordenamiento Posts y Pages

MOCK_DATA_ORDER2.json // Usado en escenarios de criterios de ordenamiento Posts y Pages

MOCK_DATA_ORDER3.json // Usado en escenarios de criterios de ordenamiento Posts y Pages

MOCK_DATA_PAGE1.json // Usado en escenarios de pruebas Pages

MOCK_DATA_PAGE2.json // Usado en escenarios de pruebas Pages

MOCK_DATA_PAGE3.json // Usado en escenarios de pruebas Pages

MOCK_DATA_POST1.json // Usado en escenarios de pruebas Posts

MOCK_DATA_POST2.json // Usado en escenarios de pruebas Posts

MOCK_DATA_POST3.json // Usado en escenarios de pruebas Posts

MOCK_DATA_TAGS.json // Usado en escenarios de pruebas Tags

MOCK_DATA_URL.json // Usado en diversos escenarios de pruebas

MOCK_DATA_USER_PASSWORD.json // Usado en diversos escenarios de pruebas Login

**Pseudo Aleatorias** - Construidas con Mockaroo generando esquemas dinámicos de consulta vía URL. Todas las pruebas que contienen en el nombre del script la palabra "pseudo". Pueden consultarse dentro de cada script la URL utilizada internamente para el llamado dinámico al sitio Mockaroo.

La técnica pseudo-aleatoria con Mockaroo implica generar datos que parecen aleatorios pero que en realidad son el resultado de procesos deterministas. Para ello, creamos una cuenta en Mockaroo. Luego configuramos los campos que necesitamos para probar, especificando el tipo de datos para cada uno (por ejemplo, nombres, direcciones, correos electrónicos, fechas, etc.).

Al generar los esquemas obtuvimos la URL del API configurado por Mockaroo. Para integrar estos datos en los escenarios de pruebas, se usa la URL del API de Mockaroo y así obtener los datos durante la ejecución de cada prueba.

**Casos de Pruebas desarrollados** 

A continuación se listan los 120 de Prueba desarrolados para esta tarea:

01_invalidLogin_aleatorio.cy.js

02_invalidLoginDatosLargos_aleatorio.cy.js

03_invalidLoginDatosImagen_aleatorio.cy.js

04_invalidLoginPassword_aleatorio.cy.js

05_invalidLogin_apriori.cy.js

06_invalidLoginDatosLargos_apriori.cy.js

07_invalidLoginDatosImagen_apriori.cy.js

08_invalidLoginPassword_apriori.cy.js

09_invalidLoginPassword_pseudo.cy.js

10_createPost_aleatorio.cy.js

11_createEditPost_aleatorio.cy.js

12_createPostTituloCorto_aleatorio.cy.js

13_createPostTituloNumerico_aleatorio.cy.js

14_createPostExcerpt_aleatorio.cy.js

15_createPostURL_aleatorio.cy.js

16_orderPost_aleatorio.cy.js

17_orderPostFeatured_aleatorio.cy.js

18_createPost_apriori.cy.js

19_createPostImage_aleatorio.cy.js

20_createEditPost_apriori.cy.js

21_createPostTituloCorto_apriori.cy.js

22_createPostTituloNumerico_apriori.cy.js

23_createPostExcerpt_apriori.cy.js

24_createPostURL_apriori.cy.js

25_orderPost_apriori.cy.js

26_orderPostFeatured_apriori.cy.js

27_createPost_pseudo.cy.js

28_createEditPost_pseudo.cy.js

29_createPostExcerpt_pseudo.cy.js

30_orderPost_pseudo.cy.js

31_createValidTag_aleatorio.cy.js

32_createTagWithoutName_aleatorio.cy.js

33_createTagWithoutDescription_aleatorio.cy.js

34_createTagWithoutColor_aleatorio.cy.js

35_createTagInvalidColor_aleatorio.cy.js

36_createTagInvalidDescription_aleatorio.cy.js

37_createTagDifferentOrder_aleatorio.cy.js

38_createTagDifferentOrderColorName_aleatorio.cy.js

39_createTagDifferentOrderNameDesc_aleatorio.cy.js

40_createTagDifferentOrderSlugColor_aleatorio.cy.js

41_createTagDifferentNameDelete_aleatorio.cy.js

42_createTagSlugDelete_aleatorio.cy.js

43_createTagTextoLargo_aleatorio.cy.js

44_createTagTextoLargoFail_aleatorio.cy.js

45_createTagTextoLargoColor_aleatorio.cy.js

46_createTagTextoLargoColorFail_aleatorio.cy.js

47_createTagTextoLargoColorFail2_aleatorio.cy.js

48_createTagOnlyName_aleatorio.cy.js

49_createTagOnlyDescription_aleatorio.cy.js

50_createTagOrderSlugDescriptionName_aleatorio.cy.js

51_createTag_apriori.cy.js

52_createTagWithColor_apriori.cy.js

53_createTagSlug_apriori.cy.js

54_createTagMetadata_apriori.cy.js

55_createTagCanonicalURL_apriori.cy.js

56_createTag_pseudo.cy.js

57_createTagWithColor_pseudo.cy.js

58_createTagSlug_pseudo.cy.js

59_createTagMetadata_pseudo.cy.js

60_createTagCanonicalURL_pseudo.cy.js

61_createPage_aleatorio.cy.js

62_createEditPage_aleatorio.cy.js

63_createPageTituloCorto_aleatorio.cy.js

64_createPageTituloNumerico_aleatorio.cy.js

65_createPageExcerpt_aleatorio.cy.js

66_createPageURL_aleatorio.cy.js

67_orderPage_aleatorio.cy.js

68_orderPageFeatured_aleatorio.cy.js

69_createPageImage_aleatorio.cy.js

70_createPageTituloLargo_aleatorio.cy.js

71_createPage_apriori.cy.js

72_createEditPage_apriori.cy.js

73_createPageTituloNumerico_apriori.cy.js

74_createPageExcerpt_apriori.cy.js

75_createPageURL_apriori.cy.js

76_orderPage_apriori.cy.js

77_orderPageFeatured_apriori.cy.js

78_createPageTituloCorto_apriori.cy.js

79_createPostRegularExpression_aleatorio.cy.js

80_createPageTituloLargo_apriori.cy.js

81_createPage_pseudo.cy.js

82_createEditPage_pseudo.cy.js

83_createPageTituloNumerico_pseudo.cy.js

84_createPageExcerpt_pseudo.cy.js

85_createPageURL_pseudo.cy.js

86_orderPage_pseudo.cy.js

87_orderPageFeatured_pseudo.cy.js

88_createPageRegularExpression_apriori.cy.js

89_createTagRegularExpression_aleatorio.cy.js

90_createPageTituloLargo_pseudo.cy.js

91_createMember_aleatorio.cy.js

92_deleteMember_aleatorio.cy.js

93_updateMember_aleatorio.cy.js

94_exportMember_aleatorio.cy.js

95_filterMember_aleatorio.cy.js

96_createMemberNegativo_aleatorio.cy.js

97_deleteAnyMember_aleatorio.cy.js

98_updateAnyMember_aleatorio.cy.js

99_filterMemberNegativo_aleatorio.cy.js

100_importMember_aleatorio.cy.js

101_createMember_apriori.cy.js

102_deleteMember_apriori.cy.js

103_updateMember_apriori.cy.js

104_exportMember_apriori.cy.js

105_filterMember_apriori.cy.js

106_createMemberNegativo_apriori.cy.js

107_deleteAnyMember_apriori.cy.js

108_updateAnyMember_apriori.cy.js

109_filterMemberNegativo_apriori.cy.js

110_importMember_apriori.cy.js

111_createMember_pseudo.cy.js

112_deleteMember_pseudo.cy.js

113_updateMember_pseudo.cy.js

114_exportMember_pseudo.cy.js

115_filterMember_pseudo.cy.js

116_createMemberNegativo_pseudo.cy.js

117_deleteAnyMember_pseudo.cy.js

118_updateAnyMember_pseudo.cy.js

119_filterMemberNegativo_pseudo.cy.js

120_importMember_pseudo.cy.js


**Reporte de incidencias**

Se utilizó el producto JIRA para registar las 10 incidencias solicitadas que pueden consultar a través del siguiente link público:

https://uniandes-team-coco.atlassian.net/jira/software/c/projects/GHOSTANDES/issues?jql=project%20%3D%20%22GHOSTANDES%22%20ORDER%20BY%20created%20DESC

El proyecto GhostAndes es publico, puede iniciar sesion con cualquier usuario/password del dominio uniandes.edu.co y podra visualizarlo.

Quedaron registradas con los identificadores: GHOSTANDES-12 al GHOSTANDES-21