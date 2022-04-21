# BUILD

## Android 
### DEBUG

    ionic cap add android
    ionic cap copy 
    ionic cap sync
    ionic cap open android

Su Android Studio fare la Build per apk

> **OCCHIO ALLE CLASSI PRIVATE**

### PROD

    ionic capacitor build android --prod
    
## Splashscreen e Icon

    npm install -g cordova-res

cordova-res expects a Cordova-like structure: place one icon and one splash screen file in a top-level resources folder within your project, like so:

resources/
├── icon.png
└── splash.png
Next, run the following to generate all images then copy them into the native projects:

    cordova-res ios --skip-config --copy
    cordova-res android --skip-config --copy


**Oppure**
res -> new -> Image Assets
In android studio


## Browser

    ionic build --engine=browser --prod


# GOOGLE AUTH API

## DEBUG

1. da [console.cloud.google.com](https://console.cloud.google.com/apis/credentials) creare nuove credenziali **_ID client OAuth_**

	- Inserire localhost e localhost:8100
	
2. andare su Firebase e creare un'applicazione android

	- nome pacchetto uguale ad applicazione
	- creare uno SHA1 con il seguente comando
	- **password: android**


	  ```
	  keytool -list -v -alias androiddebugkey -keystore Users/KW03\.android\debug.keystore
	  ```
		
3. Verrà creata anche su console.cloud.google.com

4. Usare la chiave di OAuth creata nel punto 1) per autenticazione web e app.

	- in index.html aggiungere

	   ```
           <meta name="google-signin-scope" content="profile email" />
	   <meta name="google-signin-client_id" content="<token OAuth>" />
	   ```
		
	- Aggiungere in capacitor.json:

	   ```
	   "GoogleAuth": {
	     "scopes": ["profile","email"],
	     "serverClientId": "<token OAuth>",
	     "androidClientId": "<token OAuth>",
	     "clientId": "<token OAuth>",
	     "forceCodeForRefreshToken": true,
	     "grantOfflineAccess": false
	   }
	   ```

	- in string.xml (android > app > src > main > res)

	  ```
	  <string name="server_client_id"> <token OAuth> </string>
	  ```

5. Infine aggiungere `google-services.json` in `android/app`

> [VIDEO YOUTUBE](https://www.youtube.com/watch?v=GwtpoWZ_78E)

> [LINK SITO](https://enappd.com/blog/google-login-in-ionic-capacitor-app-with-angular/178/)

## PROD

> [Guida apk firmata](https://developer.android.com/studio/publish/app-signing#generate-key)

# APPLICATIONID DINAMICO IN BASE A BUILD

> Bisogna per forza usare capacitor.config.ts per poter avere appid dinamico.

Prima di aggiungere ios e android

```
npm run build
```

Poi procedere con 

```
npm install @capacitor/ios @capacitor/android
npx cap add ios
npx cap add android
```


Quindi modificare `build.gradle` in `/android/app/build.gradle` e sotto il blocco `android` aggiungere

```
flavorDimensions "environment"
productFlavors {
    free {
       dimension "environment"
       applicationIdSuffix ".free"
       manifestPlaceholders = [displayName:"My App free"]
    }
    pro {
       dimension "environment"
       applicationIdSuffix ".pro"
       manifestPlaceholders = [displayName:"My App pro"]
   }
}
```

* Android does not provide a “default” flavor. In this guide, the non-QA environment is called “dev”.
* applicationIdSuffix will append .qa to the end of the bundle ID.
* manifestPlaceholders are values that are usable in AndroidManifest.xml. `android:label="${displayName}"`
	
Ma è possibile aggiungere altre opzioni.

Inoltre si possono cambiare le build come indicato [qui](https://developer.android.com/studio/build/build-variants#build-types)

In `capacitor.config.ts` cambiare il file in:

```
import {CapacitorConfig} from '@capacitor/cli';

let config: CapacitorConfig;

const baseConfig: CapacitorConfig = {
  appId: 'com.test.app',
  appName: 'test-app',
  webDir: 'www',
  bundledWebRuntime: false
};

switch (process.env.NODE_ENV) {
  case 'pro':
    config = {
      ...baseConfig,
      android: {
        flavor: 'pro',
      },
      plugins: {
        // eslint-disable-next-line @typescript-eslint/naming-convention
        GoogleAuth: {
          scopes: ['profile', 'email'],
          serverClientId: '691447953280-3epm6emn8r8npqo463318073rrj7s8qj.apps.googleusercontent.com',
          clientId: '691447953280-3epm6emn8r8npqo463318073rrj7s8qj.apps.googleusercontent.com'
        }
      }
    };
    break;
    case 'free':
    config = {
      ...baseConfig,
      android: {
        flavor: 'free',
      },
      plugins: {
        // eslint-disable-next-line @typescript-eslint/naming-convention
        GoogleAuth: {
          scopes: ['profile', 'email'],
          serverClientId: '691447953280-8he6vnaa1g6o5sqejb77ugomagkujo74.apps.googleusercontent.com',
          clientId: '691447953280-8he6vnaa1g6o5sqejb77ugomagkujo74.apps.googleusercontent.com'
        }
      }
    };
    break;
  default:
    config = {
      ...baseConfig,
      android: {
        flavor: 'pro',
      },
      plugins: {
        // eslint-disable-next-line @typescript-eslint/naming-convention
        GoogleAuth: {
          scopes: ['profile', 'email'],
          serverClientId: '691447953280-8he6vnaa1g6o5sqejb77ugomagkujo74.apps.googleusercontent.com',
          clientId: '691447953280-8he6vnaa1g6o5sqejb77ugomagkujo74.apps.googleusercontent.com'
        }
      }
    };
    break;
}


export default config;
```

E nello switch aggiungere chiavi che si usano nelle rispettive build.

Infine per eseguire una build specifica usare i comandi:

```
NODE_ENV=qa npx cap copy
NODE_ENV=qa npx cap run ios     #NODE_ENV=qa npx cap run android
```

IMPORTANTE: usare git bash per questi comandi

Infine aggiungere `google-services.json` in `android/app`, **bisogna cambiarlo ad ogni build**

Per fare lo switch delle build scegliere la build sulla sinistra in Android Studio, se ancora non ci sono le build andare in file > Sync Project with Gradle Files


# DEEPLINK

[Link Capacitor](https://capacitorjs.com/docs/guides/deep-links#create-site-association-file)

In app.component.ts importare:

```
import { Component, NgZone } from '@angular/core';
import { Router } from '@angular/router';
import { App, URLOpenListenerEvent } from '@capacitor/app';
```

Poi nel costruttore:

```
constructor(private router: Router, private zone: NgZone) {
    this.initializeApp();
}
```


Infine aggiungere la funzione:

```
addDeeplinkListener() {
    App.addListener('appUrlOpen', (event: URLOpenListenerEvent) => {
        this.zone.run(() => {
            // Example url: https://businesstest.thegaintime.com/tabs/tab2
            // slug = /tabs/tab2
            const slug = event.url.split(".com").pop();
            if (slug) {
                this.router.navigateByUrl(slug);
            }
            // If no match, do nothing - let regular routing
            // logic take over
        });
    });
}
```

## Creare file assetlinks.json

1. Creare il fingerprint SHA256 dell'apk
2. Andare in questo [link](https://developers.google.com/digital-asset-links/tools/generator) e generare il JSON
3. Copiare il file all'interno della cartella del sito principale (es. businesstest.thegaintime.com) `.well-known/assetlinks.json`
4. Tornare sul sito e testare se è stato fatto correttamente
5. Aggiungere intent-filter in `AndroidManifest.xml:
   ```
   <intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="[scheme]" android:host="[host]" />
   </intent-filter>
   ```
   
   `[scheme]`: Prima parte dell'url
   `[host]`: Parte seconda dell'url
   `[path]`: path dell'applicazione dove mandare l'utente

   Esempio completo: [scheme]://[host]/[path]

   

# Live Reload

## Su ADV

    ionic capacitor run android -l --external

## Senza aprire una nuova finestra

    ionic serve --no-open

## Con Server aperto

`--host`: opzionale.

    `ionic serve --external --host=192.168.99.209`
