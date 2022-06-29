Link utili

* https://thinkrx.io/


## Chiamate temporizzate

- Call
    ```
   obs$ = (start: Date, stop: Date) => interval(1000).pipe(
   		switchMap(_ => {
   		  // console.log('Doing API call');
   		  return of(this.isBeginning(start, stop));
   	    })
	);
    ```
- Controller

    ```private subscription: Subscription;
    this.subscription = this.lessonsService.obs$().subscribe(res => {
    	console.log(res);
    	this.isBeginning = res;
    });
    ```


## Login con enter

Aggiungere all'input:

    enterkeyhint="go" (keyup.enter)="login()"

## Stop event propagation

    $event.stopPropagation();

## Iterate properties of objects

		for(let prop in this.client_presses) {
		  if (Object.prototype.hasOwnProperty.call(this.client_presses, prop)) {
			this.clients.push(prop);
		  }
		};
		
		// Per entrare negli elementi della proprietà
		for(let prop in this.client_presses) {
          if (Object.prototype.hasOwnProperty.call(this.client_presses, prop)) {
            this.clients.push(prop);
          }
          this.client_presses[prop].forEach(element => {
            this.presses.push(element);
          });
        };

## Emettere solo un risultato

    this.authService.user.pipe(first()).subscribe((res) => {})

## Cambiare font all'intera applicazione

In **variable.css**

    @import url(https://fonts.googleapis.com/css?family=Inter);
    :root {
     	--ion-font-family: 'Montserrat';
		...
	}

## Togliere menu da button con tasto destro

     this.pressBtn.nativeElement.oncontextmenu = function(event) {
    	  event.preventDefault();
    	  event.stopPropagation();
    	  return false;
    	};
		
## Funzione BackBtn()

Salvo in localstorage le informazioni dinamiche dell'url per tornare indietro.

    backBtn(){
        if(this.device_id){
	      return 'home/device/' + this.device_id;
	} else if(localStorage.getItem(this.device_id)){
	      this.device_id = localStorage.getItem(this.device_id);
	      return 'home/device/' + this.device_id;
	} else {
	      return '/home';
	}
    }	


## Link per navigate migliore

Da restApi creare una get per avere il base url.

    this.router.navigate([this.router.url + '/components']);

## Funzione per modificare un elemento e rispettivamente cambiare quello dopo

```
let nextStep = false;
this.singleOcir.list.forEach((task, index) => {
	/*
	* Risparmia un ciclo di for perché l'elemento dopo viene aggiunta la classe
	* 'task-is-doing' senza fare altre operazioni
	*/
	if(nextStep){
		task.checked = 'task-is-doing';
		nextStep = false;
	}
	if(task.id == el.id){
		task.checked = 'task-done';
		nextStep = true;

		if(index == this.singleOcir.list.length -1){
			this.tasksCompleted = true;
		}
	}
});
```

## Condividere un oggetto in tutta l'app

```
// BehaviorSubject è dove faccio il next a aggiorno i dati
 _globalFarm: BehaviorSubject<Farm> = new BehaviorSubject<Farm>(null);
// asObservable è dove faccio il subscribe per prendere i dati
 globalFarm = this._globalFarm.asObservable();
 ```
 
 ##Ciclare nel .model
 
```
for(var key in data) {
	this['_'+key] = data[key] ?? null;
}
```


## Start server con PHP

La **porta** può essere qualsiasi.

Locale:
    /c/xampp/php/php.exe -S localhost:8000

Esterno:
    /c/xampp/php/php.exe -S 192.168.99.209:8000

## Test array se contiene uno dei valori indicati

```
[1, 2, 3].find((value) => value == modalType) != undefined;
```
