Welcome to the zurvive wiki!

Esta es una api de backend escrita en javascript para node
Una vez ejecutado WebServer.js el servidor de archivos ya esta en funcionamiento en el puerto 80 (por defecto)

La pagina sirve de host para todo tipo de archivos excepto archivos sin extensión
Si alguien intenta entrar a un directorio se busca index.html en ese directorio

Config:

una carpeta diferente para cada host o subdominio
`config.hosts = { localhost:"/public" } // hostname:"/path"`
si se intenta entrar con otro dominio que no este declarado la página responderá con un texto indicando que no se puede acceder

`config.forbiddenExt = [ ".js" ] // dejar descargar todo excepto archivos .js`

Las consultas de documentos son parecidas al formato ckan https://docs.ckan.org/
