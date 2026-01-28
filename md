Un sitio web legimito o ilegitimo tiene archivos javascript que tienen funciones en base a su publicidad. 

Nivel 1: Si el sitio es normal, puedes ir a F12 Network/Network Requesting Blocking / Enable Network Request Blockin / (www.adsitio.com)
- Cabe mencionar que solo persiste manteniendo el F12 o puedes crear una persistencia yendo a Sources/Page. Click derecho Override Content o guardarlo en la carpeta creada en Sources/Overrides. Puedes modificar el archvio ejemplo. console.log("Publicidad mitigada");
- Hacer lo mismo con todos los posibles ejemplo: ad.js


Nivel 2: Utilizar el navegador Brave, y en su brave://settings/shields/filters... "Custom Fitlers" podes colocar la clase del div entero de la deteccion del Adblock, esto persiste siempre, ejemplo "sitiodeejemplo.com###guard-overlay
" las dos hashtags es para decirle que oculte el contenedor, el siguiente hashtags es para indicarle el ID. 
