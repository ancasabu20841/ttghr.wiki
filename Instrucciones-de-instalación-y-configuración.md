#   Instrucciones de instalación y configuración.
 

##  WSL Setup script para laravel ambiente desarrollo

 ### Como Instalar

1. Setup WSL en su Windows PC -> https://docs.microsoft.com/en-us/windows/wsl/install-win10
2. Suba el contenedor `sail up -d`

3. Clonar este repositorio
`https://github.com/ancasabu20841/ttghr.git`

`cd ~/`
`git clone https://github.com/ancasabu20841/ttghr.gitt`

4. Cambiar a la ruta del repositorio
 
`cd ttghr`

5. Ejecute en la consola `composer install`
6. Instalar dependencias npm   `npm install`
7. Ejecutar migraciones `sail artisan migrate`
8. Ejecutar seeders `php artisan db:seed`
9. compilar assets ejecutar `npm run dev`
10. Acceder al sitio ` npm run dev

> dev
> vite

Port 5173 is in use, trying another one...

  VITE v5.1.4  ready in 606 ms

  ➜  Local:   http://localhost:5174/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help

  LARAVEL v10.46.0  plugin v1.0.2

  ➜  APP_URL: http://localhost`

