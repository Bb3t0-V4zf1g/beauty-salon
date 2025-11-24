# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

BeautyControl App - Sistema de Gestión de Estética
Bienvenido a BeautyControl. Esta es una aplicación desarrollada en React diseñada para funcionar de manera multiplataforma:
Web: Accesible desde cualquier navegador.
Móvil (Android/iOS): Empaquetable como App nativa.
Escritorio: Ejecutable en PC/Mac.
🚀 1. Ejecución Web (Inicio Rápido)
Para probar la aplicación inmediatamente en tu navegador como desarrollador:
Prerrequisitos
Tener instalado Node.js.
Pasos
Crea un nuevo proyecto de React (si no tienes uno):

npx create-react-app beauty-salon
cd beauty-salon

Instala las dependencias de iconos y estilos:

npm install lucide-react tailwindcss

(Nota: Asegúrate de configurar Tailwind CSS en tu proyecto).
Copia el código: Reemplaza el contenido de src/App.js con el código proporcionado en BeautyApp.jsx.
Inicia el servidor:

npm start

La app se abrirá en http://localhost:3000.
📱 2. Conversión a App Móvil (Android / iOS)
Para convertir este código web en una aplicación instalable (.apk o .ipa), utilizamos Capacitor.
Paso A: Preparar Capacitor
En la terminal de tu proyecto:
Compila la versión web de producción:

npm run build

Instala Capacitor:

npm install @capacitor/core @capacitor/cli
npx cap init
# Te pedirá nombre (BeautyControl) y ID (com.beauty.app)

Instala la plataforma Android (o iOS si estás en Mac):

npm install @capacitor/android
npx cap add android
Paso B: Generar la App
Sincroniza el código web con la carpeta nativa:

npx cap sync

Abre el proyecto en Android Studio:

npx cap open android

En Android Studio, presiona el botón "Run" (Play) para emularlo o conecta tu celular por USB para instalar la App.
💻 3. Conversión a App de Escritorio (Windows/Mac)
Para tener un icono en el escritorio y que funcione como un programa .exe, usamos Electron.
Instala Electron en el proyecto:

npm install --save-dev electron

Crea un archivo main.js en la raíz con la configuración básica de Electron.
En package.json, cambia el punto de entrada "main": "main.js" y añade un script "electron": "electron .".
Ejecuta:

npm run electron
**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
