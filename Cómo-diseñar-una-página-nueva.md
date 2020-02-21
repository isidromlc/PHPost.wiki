## Crear archivo .php

Para diseñar una página nueva, debe crear un nuevo archivo en la carpeta /inc/php/ con la extensión .php y el nombre que desee darle a su página.

Si el nombre de su archivo es ejemplo.php la página será accesible desde `misitio.com/ejemplo/`

En caso de que usted quiera darle un nombre personalizado, puede hacerlo desde el archivo .htaccess creando una regla específica para este archivo.

Puede usar la siguiente plantilla para su archivo: 

```
<?php 
/**
 * Controlador
 *
 * @name    NOMBRE DEL ARCHIVO.php
 * @author  NOMBRE DEL AUTOR
*/
/**********************************\

*	(VARIABLES POR DEFAULT)		*

\*********************************/

	$tsPage = "NOMBRE DEL TEMPLATE";	// XXXXXXX.tpl -> PLANTILLA PARA MOSTRAR CON ESTE ARCHIVO (DEBE EXISTIR EN EL TEMA ACTUAL DENTRO DE LA CARPETA /templates/).
	$tsLevel = 0;		// NIVEL DE ACCESO A ESTA PAGINA. => VER FAQs
	$tsAjax = empty($_GET['ajax']) ? 0 : 1; // LA RESPUESTA SERA AJAX?
	$tsContinue = true;	// CONTINUAR EL SCRIPT
	
/*++++++++ = ++++++++*/

	include "../../header.php"; // INCLUIR EL HEADER

	$tsTitle = $tsCore->settings['titulo'].' - '.$tsCore->settings['slogan']; // TITULO DE LA PAGINA ACTUAL

/*++++++++ = ++++++++*/

	// VERIFICAMOS EL NIVEL DE ACCESO ANTES CONFIGURADO
	$tsLevelMsg = $tsCore->setLevel($tsLevel, true);
	if($tsLevelMsg != 1){	
		$tsPage = 'aviso';
		$tsAjax = 0;
		$smarty->assign("tsAviso",$tsLevelMsg);
		//
		$tsContinue = false;
	}
	//
	if($tsContinue){

/**********************************\

* (VARIABLES LOCALES ESTE ARCHIVO)	*

\*********************************/

//Aqui insertar variables que necesitemos por ejemplo $_GET.

/**********************************\

*	(INSTRUCCIONES DE CODIGO)		*

\*********************************/

//Codigo Personalizado

/**********************************\

* (AGREGAR DATOS GENERADOS | SMARTY) *

\*********************************/
	} // Fin $tsContinue

if(empty($tsAjax)) { // SI LA PETICION SE HIZO POR AJAX DETENER EL SCRIPT Y NO MOSTRAR PLANTILLA, SI NO ENTONCES MOSTRARLA.

	$smarty->assign("tsTitle",$tsTitle);	// AGREGAR EL TITULO DE LA PAGINA ACTUAL

	/*++++++++ = ++++++++*/
	include("../../footer.php");
	/*++++++++ = ++++++++*/
}
```

## Crear Template

A continuación, debe crear el template dentro del tema dentro de la carpeta /templates/, por defecto, puede usar esta plantilla que ya muestra el header y el footer del tema:
```
{include file='sections/main_header.tpl'}
<!-- CONTENIDO DE NUESTRO SITIO -->
{include file='sections/main_footer.tpl'}
```

_Nota: Si desea más información sobre los templates, lo invitamos a visitar la documentación de [Smarty](https://github.com/smarty-php/smarty), el motor de templates usado por Phpost_
