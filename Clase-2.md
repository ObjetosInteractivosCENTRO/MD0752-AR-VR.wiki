## Fecha
8 de marzo de 2018.

## Enseñándole a la _compu_ a identificar colores

En la clase de hoy hicimos nuestro primer proyecto de **Realidad Aumentada**: le enseñamos a la computadora a identificar un determinado color y substituirlo en tiempo real por otro. 

Imagen Original:

![Antes](https://github.com/ObjetosInteractivosCENTRO/MD0752-AR-VR/blob/master/clase_2/ColorVision/Support/1.png)

Imagen después del análisis:

![Despues](https://github.com/ObjetosInteractivosCENTRO/MD0752-AR-VR/blob/master/clase_2/ColorVision/Support/2.png)


Estos fueron los primeros pasos que damos en _Computer Vision_ y que nos abrirán las puertas para comenzar a hacer proyectos más complicados de _AR/VR_.

El código de la clase lo pueden encontrar en del [repositorio](https://github.com/ObjetosInteractivosCENTRO/MD0752-AR-VR) de la materia dentro de la carpeta:

**_clase2/ColorVision_**

Para tener el código en sus computadoras recuerden hacer un _PULL_:

```
git pull origin master
```

Paralelamente, también aprendimos las _best practices_ en el desarrollo en Unity con scripts de C#:

1. Nuestros proyectos deben presentar el siguiente formato en la _Hierarchy_:

![Unity](https://github.com/ObjetosInteractivosCENTRO/MD0752-AR-VR/blob/master/clase_2/ColorVision/Support/3.png)

2. Nuestros scripts de C# deben presentar el siguiente formato:

```
/*
 *
 * Nombre del script
 * 
 * 
 * Breve descripción del script
 * ¿Qué hace el script?
 * 
 * 
 * Nombre del developer
 * Fecha
 *
 */


using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class NombreDelScript : MonoBehaviour {


	/*
	 *****************************************
	 *****************************************
	 * VARIABLES
	 *****************************************
	 *****************************************
	 */

	//En esta sección se encuentran todas la variables que necesitaremos en el script.


	/*
	*****************************************
	*****************************************
	* LIFE CYCLE METHODS
	*****************************************
	*****************************************
	*/

	// En esta sección se encuentrán los métodos esenciales
	// que todo Script debe tener: Start(), Update() e Initialize()

	// Este método se llama sólo una vez al iniciar nuestro programa
	void Start () {
		Initalize();
	}

	// Este método se llama cada frame
	void Update () {
	}

	void Initalize(){
	}



	/*
	 *****************************************
	 *****************************************
	 * METHODS
	 *****************************************
	 *****************************************
	 */

	// En esta sección se encuentran los métodos

       void MiMetodo(){

       }


}

```

