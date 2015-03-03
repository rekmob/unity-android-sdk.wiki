###1) Importing plugin package
Create a new unity project and import "RekmobUnityPlugin.unitypackage" file into your **Assets** folder via **Assets** > **Import Package** > **Custom Package** menu.

![rekmob unity package](https://rekmob.s3.amazonaws.com/rekmobWiki/Unity/CustomAsset.png)

![import package](https://rekmob.s3.amazonaws.com/rekmobWiki/Unity/import-rekmob-plugin.jpg)

###2) Google Play Services
Copy **Google play services** project to **Assets** / **Plugins** / **Android**  folder.

###3) Creating GameObject
Create a new GameObject via **GameObject** > **Create Empty** . Select newly created gameObject and click **Add Component** from gamobject properties menu, create a "New Script" file from popup menu with name "RekmobAdScript.cs"

![create new gameobject package](https://rekmob.s3.amazonaws.com/rekmobWiki/Unity/Screen%20Shot%202015-03-02%20at%2015.47.25.png)

###4) Edit **RekmobAdScript.cs** like following lines.
```
using UnityEngine;
using System.Collections;

public class RekmobAdScript : MonoBehaviour {

	// Use this for initialization
	void Start () {
		#if UNITY_ANDROID
		RekmobAndroid.createBanner( "Your Banner Id", RekmobAdPlacement.BottomCenter );
		#endif

		//other codes
	}
	
	// Update is called once per frame
	void Update () {
	  //other codes
	}
}

```

###5) **Build**
You can run project from **File**  > **Build & Run** after setting package **Bundle Identifier** etc. for Android.