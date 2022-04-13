## Autenticazione

- #### Generazione stringhe random  
random_bytes prende come input la lunghezza della stringa di byte (non leggibili) da generare, md5 lo trasforma in una stringa casuale di lunghezza 32 chars, 20 è un buon compromesso tra velocità e sicurezza della stringa  
    ```
           $string = md5(random_bytes(20));
    ```


