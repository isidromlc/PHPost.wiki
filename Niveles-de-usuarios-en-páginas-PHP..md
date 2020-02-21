La variable `$tsLevel` usadas en las páginas PHP puede contener un valor numérico del 0 al 4, la cual contiene la información requerida para el nivel de acceso del usuario (Validado por su rango):

* 0: Desde visitantes en adelante.
* 1: Solo visitantes.
* 2: Solo miembros.
* 3: Solo moderadores.
* 4: Solo administradores.

Es importante definir el siguiente código antes de ejecutar nuestro código (esto después de incluir el archivo "header.php"), generalmente ya viene incluido en el script por defecto:
```
	// VERIFICAMOS EL NIVEL DE ACCSESO ANTES CONFIGURADO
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
          //Nuestro Codigo
        }
```

Si desea más información de como diseñar una página nueva, puede revisar nuestra guía.