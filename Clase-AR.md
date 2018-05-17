## Fecha
26 de abril de 2018.

## Utilizando Vuforia

En la clase de hoy seguimos utilizando la librería *Vuforia* con Unity3D

### Resources

- [Modelos 3D](http://adriansantuario.com/downloads/Objetos3D.zip)

### Codigo Trump

```
/*
 *
 * ViewController
 * 
 * 
 * Breve descripción del script
 * Scripts que controla Virtual Button
 * 
 * 
 * Adrián Santuario
 * 26 Abril 2018
 *
 */


using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using Vuforia;

public class ViewController : MonoBehaviour, IVirtualButtonEventHandler, ITrackableEventHandler {

	/*
	 *****************************************
	 *****************************************
	 * VARIABLES
	 *****************************************
	 *****************************************
	 */

	private GameObject VirtualButton_2;
	private GameObject Sphere;
	private GameObject Cube;

	private GameObject ImageTarget_1;

	private TrackableBehaviour trackableBehaviour;

	private float speedRotation = 1.0f;

	private Animation TrumpAnimation;
	private GameObject Trump;

	/*
	*****************************************
	*****************************************
	* LIFE CYCLE METHODS
	*****************************************
	*****************************************
	*/


	// Use this for initialization
	void Start () {
		InitilizeVirtualButton();
		InitializeTrackableBehaviour ();
	}
	
	// Update is called once per frame
	void Update () {
	

		if(Cube.GetComponent<Renderer>().enabled && Sphere.GetComponent<Renderer>().enabled){
			//print ("LOS DOS");
			var distance = Vector3.Distance(Cube.transform.position, Sphere.transform.position);
			//print (distance);

			if(distance < 150.0f){
				Cube.GetComponent<Renderer> ().material.color = Color.blue;
				Cube.transform.eulerAngles += new Vector3 (0,10*speedRotation,0);
				TrumpAnimation.Play ("walk");
			}else{
				Cube.GetComponent<Renderer> ().material.color = Color.magenta;
				TrumpAnimation.Play ("idle");
			}


		}
	}


	/*
	*****************************************
	*****************************************
	* VIRTUAL BUTTON METHODS
	*****************************************
	*****************************************
	*/

	private void InitilizeVirtualButton(){
		VirtualButton_2 = GameObject.Find("VirtualButton_2");
		VirtualButton_2.GetComponent<VirtualButtonBehaviour> ().RegisterEventHandler (this);


		Sphere = GameObject.Find ("Sphere");
		Cube = GameObject.Find ("Cube");

		Trump = GameObject.Find ("Trump");
		TrumpAnimation = Trump.GetComponent<Animation> ();
	}


	public void OnButtonPressed(VirtualButtonBehaviour vb){
		Debug.Log(vb.name + "Pressed");
		Sphere.GetComponent<Renderer> ().material.color = Color.green;
	}

	public void OnButtonReleased(VirtualButtonBehaviour vb){
		Debug.Log(vb.name + "Released");
		Sphere.GetComponent<Renderer> ().material.color = Color.red;
	}


	/*
	*****************************************
	*****************************************
	* TRACKABLE METHODS
	*****************************************
	*****************************************
	*/

	private void InitializeTrackableBehaviour(){

		ImageTarget_1 = GameObject.Find ("ImageTarget_1");
		trackableBehaviour = ImageTarget_1.GetComponent<TrackableBehaviour> ();

		if (trackableBehaviour) {
			trackableBehaviour.RegisterTrackableEventHandler (this);
		}

	}


	public void OnTrackableStateChanged(TrackableBehaviour.Status previousStatus, TrackableBehaviour.Status newStatus){

		if(newStatus == TrackableBehaviour.Status.DETECTED || newStatus == TrackableBehaviour.Status.TRACKED || newStatus == TrackableBehaviour.Status.EXTENDED_TRACKED){
			Debug.Log (trackableBehaviour.TrackableName + " FOUD");
        }else if(previousStatus == TrackableBehaviour.Status.TRACKED && newStatus == TrackableBehaviour.Status.NO_POSE){
			Debug.Log (trackableBehaviour.TrackableName + " LOST");
		}

	}


}

```