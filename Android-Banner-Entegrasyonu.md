###1) Plugin package import etme
Yeni bir unity projesi oluşturun ve "RekmobUnityPlugin.unitypackage" dosyasını **Assets** > **Import Package** > **Custom Package** menüsünü izleyerek projeye ekleyiniz.

![rekmob unity package](https://rekmob.s3.amazonaws.com/rekmobWiki/Unity/CustomAsset.png)

![import package](https://rekmob.s3.amazonaws.com/rekmobWiki/Unity/import-rekmob-plugin.jpg)

###2) Admob için,
Admob reklamları için **Google play services** projesini **Assets** / **Plugins** / **Android** klasörüne kopyalanız.

###3) GameObject'i oluşturma
**GameObject** > **Create Empty** yoluyla bir  GameObject oluşturunuz. Oluşturulan GameObject'i seçip "Add Component" diyerek açılan menüden "New Script" seçeneğini seçip "RekmobAdScript.cs" isminde yeni bir script dosyası oluşturunuz.

![create new gameobject package](https://rekmob.s3.amazonaws.com/rekmobWiki/Unity/Screen%20Shot%202015-03-02%20at%2015.47.25.png)

###4) "RekmobAdScript.cs" dosyasını aşağıdaki gibi düzenleyiniz.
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

###5) Build Etme 
**File** > **Build & Run** yolunu izleyerek projeyi çalıştırabilirsiniz.