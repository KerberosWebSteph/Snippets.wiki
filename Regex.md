## Rimuovere spazi da una stringa
    .replace(/\s/g, "")
    
## Email
    .pattern('[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,3}$')]
	
## Time HH:mm
    new RegExp('^([0-1]?[0-9]|2[0-3]):[0-5][0-9]$')

## Datetime YYYY-MM-DD HH:mm
    new RegExp('^(\\d\\d\\d\\d)-([0]{0,1}[1-9]|1[012])-([1-9]|([012][0-9])|(3[01])) [012]{0,1}[0-9]:[0-6][0-9]$');

