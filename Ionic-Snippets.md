# Contenuti

<details><summary>Espandi contenuti</summary>
    - [Build](#Build)
      - [Init Capacitor](#Init-Capacitor)
      - [Android](#Android)
      - [iOS](#iOS)
      - [Browser](#Browser)
    - [Splashscreen e Icon](#Splashscreen-e-Icon)
    - [Google Auth API](#Google-Auth-API)
      - [Debug](#Debug)
    - [Apple Signing](#Apple-Signing)
    - [Firebase Login](#Firebase-Login)
      - [Google Signin](#Google-Signin)
      - [Facebook Signin](#Facebook-Signin)
    - [Api Key e AppId in base alla build](#Api-Key-e-AppId-in-base-alla-build)
    - [Deeplink](#Deeplink)
      - [Creare file assetlinks.json](#Creare-file-assetlinks.json)
    - [Push Notifications](#Push-Notifications)
      - [Android](#Android)
      - [iOS](#iOS)
    - [Live Reload](#Live-Reload)
      - [Su ADV](#Su-ADV)
      - [Senza aprire una nuova finestra](#Senza-aprire-una-nuova-finestra)
      - [Con Server aperto](#Con-Server-aperto)
    - [Pubblicare app](#Pubblicare-app)
    - [Cambiare nome output apk](#Cambiare-nome-output-apk)
</details>

# Build

## Init Capacitor

Installing Capacitor to an existing Ionic Project:
```
ionic integrations enable capacitor
```
Install Capacitor Plugin Dependencies:
```
npm i @capacitor/app @capacitor/haptics @capacitor/keyboard @capacitor/status-bar
```
Add Platforms:
```
ionic capacitor add android
ionic capacitor add ios
```

## Android

Per aggiungere il progetto per android:
```shell
ionic cap add android
```

### DEBUG

Comandi per fare la build debug:
```shell
NODE_ENV=dev ionic cap copy
NODE_ENV=dev ionic cap sync
NODE_ENV=dev ionic cap build android
```

Su Android Studio fare la Build per apk

> **OCCHIO ALLE CLASSI PRIVATE**

### TEST

Comandi per fare la build test:
```shell
NODE_ENV=intest ionic cap copy -c=test
NODE_ENV=intest ionic cap sync -c=test
NODE_ENV=intest ionic cap build android -c=test
```


### PROD
Comandi per fare la build prod:
```shell
NODE_ENV=prod ionic cap copy -c=production
NODE_ENV=prod ionic cap sync -c=production
NODE_ENV=prod ionic cap build android -c=production
```


> [Guida apk firmata](https://developer.android.com/studio/publish/app-signing#generate-key)
    

## iOS

```
- npm install @capacitor/ios
- sudo gem install cocoapods (se cocoa pods manca)
- ionic cap add iOS
```
1. Right-click on Terminal in Finder
2. Get Info
3. Open with Rosetta

I installed a gem that seems to be related to the symbol not found in the error:
`sudo gem install ffi`
```
- ionic cap copy -c=production
- ionic cap sync -c=production
- NODE_ENV=prod ionic cap build ios -c=production
```

Per Google Auth
- Copiare CLIENT_ID generato nel plist di firebase
- Copiare REVERSE_CLIENT_ID dal file scaricato da google in	 APP > Info > URL Types

![Schermata 2022-05-18 alle 09 56 33](https://user-images.githubusercontent.com/93142007/169546647-a57f291c-20cf-40c6-bd6e-0f50c39ee846.png)

**Per avere Google Signin bisogna per forza avere anche Apple Signin**

### Per pubblicare su Apple Store
- Generare certificato Distribution
- Andare in Accesso Portachiavi > Assistente Certificato > Richiedi un certificato da un’autorità di certificazione

![Visore ticket](https://user-images.githubusercontent.com/93142007/169546811-8eb4e0d5-087d-4997-92ca-1ea05643aca4.png)

- Inserire la mail e salvare su disco

![Assistente Certificato](https://user-images.githubusercontent.com/93142007/169547021-89875ace-20bb-4f92-aeff-4aa753bd8f30.png)

- Andare su [developer.apple.com](http://developer.apple.com/) > Certificates > Adde certificates > selezinare Apple Distribution > Caricare il file appena salvato
- Fare download del certificato e cliccare due volte per installarlo
- Finito questo andare su Xcode
- Selezionare sempre App da sinistra (mai Pods)
- Correggere gli errori per info.plist e aggiungere le seguenti voci:
![Schermata 2022-05-13 alle 13 53 23](https://user-images.githubusercontent.com/93142007/169547099-2a60d17c-aa9a-4ba6-a1a2-b05ce1417340.png)
- Assicurarsi che le icone siano giuste, in caso generarle da sito (sennò non fa caricare l’app)
- Andare su Product > Archive
- Cliccare su Validate e poi Deployment

## Browser

    ionic build --engine=browser --prod


# Splashscreen e Icon
Installare la libreria di Cordova:
```
npm install -g cordova-res
```
cordova-res expects a Cordova-like structure: place one icon and one splash screen file in a top-level resources folder within your project, like so:

* resources/
    * icon.png
    * splash.png
    * android/
        * icon-background.png
        * icon-foreground.png

Per generare le icone e lo splashscreen:
```
cordova-res ios --skip-config --copy
cordova-res android --skip-config --copy
```



# Google Auth API

## Debug

1. Nel caso non Firebase non creasse una chiave web in automatico, da [console.cloud.google.com](https://console.cloud.google.com/apis/credentials) creare nuove credenziali **_ID client OAuth_**

    - Inserire localhost e localhost:8100
	
2. andare su Firebase e creare un'applicazione android

    - nome pacchetto uguale ad applicazione
    - creare uno SHA1 con il seguente comando
    - **password: android**

    ```
    keytool -list -v -alias androiddebugkey -keystore Users/KW03\.android\debug.keystore
    ```

3. Verrà creata su console.cloud.google.com una chiave tipo `Android` e una `Applicazione web`

4. Usare la chiave `Applicazione web` creata nel punto 1) per autenticazione web e app.

   - in index.html aggiungere

      ```
      <meta name="google-signin-scope" content="profile email" />
      <meta name="google-signin-client_id" content="<token OAuth>" />
      ```
		
   - Aggiungere in capacitor.config.ts:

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
        
     - Le api in capacitor.config.ts vanno messe a mano e non con l'env perchè nelle build carica prima il ts e poi l'environment, poi si possono usare le diverse api key usando i flavors di android


5. Infine aggiungere `google-services.json` in `android/app` **(in base alla versione della build)**

> [VIDEO YOUTUBE](https://www.youtube.com/watch?v=GwtpoWZ_78E)

> [LINK SITO](https://enappd.com/blog/google-login-in-ionic-capacitor-app-with-angular/178/)

# Firebase Login
1. Creare un progetto su [Firebase](https://console.firebase.google.com/) 
2. Installare firebase con npm:
```
npm install firebase
```

3. Inizializzare Firebase (in caso arrivi da API)
```typescript

import { initializeApp } from 'firebase/app';

// in caso arrivi da API
getFirebaseSDK(): void {
    this.appLoginConfigurationService._appLoginSocial.subscribe({
        next: (res) => {
            if ( res ) {
                this.firebaseSDK = res;
                if ( this.firebaseSDK.enable ) {
                    initializeApp(this.firebaseSDK);
                }
            }
        }
    });
}

// Se scritto a mano

getFirebaseSDK(): void {
	this.firebaseSDK = {
        // Informazioni che si ottengono alla creazione del progetto su Firebase
	}
	initializeApp(this.firebaseSDK);
}
```

## Google Signin

[Link](https://firebase.google.com/docs/auth/web/google-signin)

1. Attivare il Login con Google da Firebase andando in:
   - Authentication
   - Sign-in method
   - Attivare in `Provider aggiunti` Google

2. Copiare il seguente codice in una funzione al click del pulsante:

```typescript
socialLogin(): void {
    const auth = getAuth();
    
    provider = new GoogleAuthProvider();
    provider.addScope('profile');
    provider.addScope('email');
    provider.setCustomParameters({
        prompt: 'select_account' // Per far scegliere ad ogni login l'account
    });
    
    signInWithPopup(auth, provider)
        .then((result) => {
            // This gives you a Google Access Token. You can use it to access the Google API.
            let credential = null;
            credential = GoogleAuthProvider.credentialFromResult(result);
            this.socialAuth(credential); // API
        }).catch(() => {
            // Handle Errors here.
        });
    }
}
```

## Facebook Signin

[Link](https://firebase.google.com/docs/auth/web/facebook-login)

1. Attivare il Login con Facebook da Firebase andando in:
   - Authentication
   - Sign-in method
   - Attivare in `Provider aggiunti` Facebook

2. Copiare il seguente codice in una funzione al click del pulsante:

```typescript
socialLogin(): void {
    const auth = getAuth();

	provider = new FacebookAuthProvider();
	provider.addScope('user_hometown');
	provider.addScope('user_birthday');
	provider.addScope('public_profile');
	provider.addScope('email');
	provider.setCustomParameters({
		'display': 'popup'
	});
    
    signInWithPopup(auth, provider)
        .then((result) => {
            // This gives you a Google Access Token. You can use it to access the Google API.
            let credential = null;
            credential = FacebookAuthProvider.credentialFromResult(result);
            this.socialAuth(credential); // API
        }).catch(() => {
            // Handle Errors here.
        });
    }
}
```


# Api Key e AppId in base alla build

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

```gradle
flavorDimensions: "environment"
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

```typescript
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
          serverClientId: '<server_client_id>',
          clientId: '<client_id>'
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
          serverClientId: '<server_client_id>',
          clientId: '<client_id>'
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
          serverClientId: '<server_client_id>',
	      clientId: '<client_id>'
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
NODE_ENV=qa npx cap run ios     
NODE_ENV=qa npx cap run android
```

> IMPORTANTE: usare cmd per questi comandi

Infine aggiungere `google-services.json` in `android/app`, **bisogna cambiarlo ad ogni build**

Per fare lo switch delle build scegliere la build sulla sinistra in Android Studio, se ancora non ci sono le build andare in file > Sync Project with Gradle Files

# Apple Signing

- npm i @capacitor-community/apple-sign-in
- Nella funzione per apple signing
    if (this.platform.is("ios")) {
      let options: SignInWithAppleOptions = {
        clientId: "com.gaintime.app.dev",
        redirectURI: "https://www.api.thegaintime.com/login",
        scopes: "email name"
      };

      SignInWithApple.authorize(options)
        .then((result: SignInWithAppleResponse) => {
          console.log(result);
          // Handle user information
          // Validate token with server and create new session
        })
        .catch((error) => {
          // Handle error
        });
    }

- In Xcode > App > Signing & Capabilities > Aggiungere “Sign in with Apple”


# Deeplink

[Link Capacitor](https://capacitorjs.com/docs/guides/deep-links#create-site-association-file)

In app.component.ts importare:

```typescript
import { Component, NgZone } from '@angular/core';
import { Router } from '@angular/router';
import { App, URLOpenListenerEvent } from '@capacitor/app';
```

Poi nel costruttore:

```typescript
constructor(private router: Router, private zone: NgZone)
{
    this.initializeApp();
}
```


Infine aggiungere la funzione:

```typescript
addDeeplinkListener() 
{
    App.addListener('appUrlOpen', (event: URLOpenListenerEvent) => {
        this.zone.run(() => {
            const slug = event.url.split(".com").pop();
            if (slug) {
                this.router.navigateByUrl(slug);
            }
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
   ```xml
   <intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="[scheme]" android:host="[host]" />
   </intent-filter>
   ```
   
   + `[scheme]`: Prima parte dell'url
   + `[host]`: Parte seconda dell'url
   + `[path]`: path dell'applicazione dove mandare l'utente
   + Esempio completo: `[scheme]://[host]/[path]`

# Push Notifications

[Link Capacitor](https://capacitorjs.com/docs/guides/push-notifications-firebase)

## Android

**Da scrivere**

## iOS

PS. I test si possono fare solo su dispositivo fisico, per usare un dispositivo registrare l’UDID su sito sviluppatori.

**Prerequisiti**
1. Aggiungere certificato “Apple Push Notification service SSL (Sandbox & Production)
    - Andare su https://developer.apple.com/account/resources/certificates/list 
    - Selezionare l’App ID dal menù
    - Prendere il certificato CSR dal server e caricarlo. Se da plesk andare in Domini > selezionare il dominio > Certificati SSL/TLS > Impostazioni avanzate > Selezionare di nuovo il dominio > Andare in fondo e salvare in un file la chiave CSR
2. Creare una chiave APNS - Andare su https://developer.apple.com/account/resources/certificates/list
    - Andare nel menù Keys - Cliccare sul + e aggiungere Apple Push Notifications service (APNs)
3. Su Xcode aggiungere Push Norifications da “Signing & Capabilities” Da questa finestra premere il pulsante + quando la tab “All” è selezionata, così lo aggiunge a tutte le build

**Firebase**
1. Aggiungere App iOS
2. Il `Bundle ID` deve essere uguale a `appId` configurato in `capacitor.config.ts` (si può cambiare anche direttamente in `capacitor.config.json` all’interno del progetto ios).
3. Fare il download di `GoogleService-Info.plist` e copiarlo all’interno del progetto (stesso livello `info.plist`)
4. Aggiungere la Firebase SDK via CocoaPods
    - Modificare il file Podfile sotto il progetto Pods e aggiungere sotto “target ‘App’ do” pod 'Firebase/Messaging'
    - Fare l’update del progetto con ionic cap update ios
5. Aggiungere codice per inizializzare Firebase
    - Aggiungere a `AppDelegate.swif`t “import Firebase” in cima al file e all’interno di `application(didFinishLaunchingWithOptions)` copiare `FirebaseApp.configure()` 

```
import UIKit
import Capacitor
import Firebase

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

  var window: UIWindow?

  func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    // Override point for customization after application launch.
    FirebaseApp.configure()
    return true
  }

  func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
    Messaging.messaging().apnsToken = deviceToken
    Messaging.messaging().token(completion: { (token, error) in
      if let error = error {
          NotificationCenter.default.post(name: .capacitorDidFailToRegisterForRemoteNotifications, object: error)
      } else if let token = token {
          NotificationCenter.default.post(name: .capacitorDidRegisterForRemoteNotifications, object: token)
      }
    })
  }

  func application(_ application: UIApplication, didFailToRegisterForRemoteNotificationsWithError error: Error) {
    NotificationCenter.default.post(name: .capacitorDidFailToRegisterForRemoteNotifications, object: error)
  }
```

6. Upload della APNS key su Firebase
    - Su Firebase, andare in un progetto cliccando sulla rotellina e andare in Cloud Messaging > Configurazione app Apple
    - Cambiare “Chiave di autenticazione del servizio APN”
    - ID chiave: Copiare Key ID che si trova in Certificates, Identifiers & Profiles > Keys e selezionare la chiave che si vuole usare
    - ID Team: Lo si trova in alto a destra sotto il nome


# Live Reload

## Su ADV
```
ionic capacitor run android -l --external
```
## Senza aprire una nuova finestra
```
ionic serve --no-open
```
## Con Server aperto

`--host`: opzionale.

`ionic serve --external --host=192.168.99.209`


# Pubblicare app

* [Firmare app creando un keystore](https://developer.android.com/studio/publish/app-signing)
* [Pubblicare e update](https://support.google.com/googleplay/android-developer/answer/9859350?hl=en)


# Cambiare nome output apk

[Link](https://www.geeksforgeeks.org/how-to-change-the-default-generated-apk-name-in-android-studio/)

1. Updating your build.gradle file to change the APK file name
```
buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
        // add the code from below line.
        applicationVariants.all{
            // this method is use to rename your all apk weather
            // it may be signed or unsigned(debug apk)
            variant ->
                variant.outputs.each{
                    // on below line we are setting a
                    // name to our apk as GFG.apk
                    output->
                        def name = "GFG.apk"
                        // on below line we are setting the
                        // outputFile Name to our apk file.
                        output.outputFileName = name
                }
       }
}
```

# Diagramma

```mermaid
stateDiagram
    direction LR
    [*] --> A
    A --> B
    state B {
        direction LR
        a --> b
    }
    B --> D
```
