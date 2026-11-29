🐾 Centro Médico Mr. Patitas

Aplicación móvil con React Native, Expo Router y TypeScript para gestionar solicitudes de atención, agenda de citas, mascotas, vacunas e historial clínico. Funciona sin conexión gracias a SQLite y sincroniza sus datos con Firebase cuando hay internet.

Funcionalidades
Requisito Cómo se cubre
Autenticación Firebase Authentication (correo y contraseña): registro, inicio y cierre de sesión, recuperación de contraseña y sesión persistente. Solo los usuarios autenticados acceden a las pantallas internas.
Gestión de datos CRUD de solicitudes, mascotas y citas, con historial por usuario: el cliente solo ve lo suyo y el administrador ve todo.
Persistencia local SQLite (expo-sqlite): la app funciona sin conexión y recupera sus datos al reiniciar.
API REST Catálogo de productos (https://dummyjson.com/products) con estados de carga, error y reintento.
Firebase Authentication, Cloud Firestore (sincronización) y Cloud Storage (preparado; ver Limitaciones conocidas).
Sincronización Los cambios hechos sin internet se guardan en una cola local y se envían a Firestore al volver la conexión, sin duplicados.
Interfaz Navegación con Expo Router, componentes reutilizables, avisos de conexión y de cambios pendientes, y mensajes y cargadores en cada acción.
Distribución APK (preview) y AAB firmado (production) generados con EAS Build.

Pantallas: Login / Registro, Inicio, Solicitudes (listado, creación, detalle y edición), Mascotas, Agenda, Servicios y precios, Catálogo REST y Perfil / Cerrar sesión.

Arquitectura
text
┌─────────────────────────────────────────────┐
│ Presentación (React Native + Expo Router) │
│ pantallas · componentes · hooks · Context │
└──────────────────────┬──────────────────────┘
│
┌──────────────────────▼──────────────────────┐
│ Dominio │
│ entidades · reglas · contratos de repositorio│
└──────────────────────┬──────────────────────┘
│
┌──────────────────────▼──────────────────────┐
│ Infraestructura │
│ repositorios · servicios │
└───┬─────────────┬─────────────┬─────────────┘
│ │ │
┌───▼────┐ ┌─────▼──────┐ ┌───▼──────────────┐
│ SQLite │ │ API REST │ │ Firebase │
│ local │ │ (productos)│ │ Auth · Firestore │
└───┬────┘ └────────────┘ └───▲──────────────┘
│ cola sync_outbox │
└───────── sincronización ──┘
Requisitos
Node.js compatible con la versión de Expo declarada en package.json y npm.
Android Studio con un emulador Android o un dispositivo físico con depuración USB para probar las funciones nativas.
Un proyecto de Firebase con sus reglas de seguridad publicadas (el equipo usa el proyecto mr-patitas).
Instalación y ejecución
Descarga el proyecto y abre su carpeta en Visual Studio Code.
Instala las dependencias:
bash
npm install
Copia .env.example como .env y completa los valores (ver Variables de entorno).
Ejecuta la aplicación:
bash
npx expo start
Pulsa a para abrir Android o escanea el QR con Expo Go. Para limpiar la caché: npx expo start -c.
Variables de entorno

Los nombres con el prefijo EXPO*PUBLIC* se incorporan a la app, así que no deben contener claves privadas de servidor. La seguridad de los datos depende de las reglas de Firestore y Storage, no de ocultar la configuración del cliente.

Variable Descripción
EXPO_PUBLIC_FIREBASE_API_KEY Clave de la aplicación web de Firebase
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN Dominio de autenticación
EXPO_PUBLIC_FIREBASE_PROJECT_ID ID del proyecto
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET Bucket de Storage
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID ID del remitente
EXPO_PUBLIC_FIREBASE_APP_ID ID de la aplicación
EXPO_PUBLIC_API_BASE_URL URL base del servicio REST (por defecto https://dummyjson.com)
EXPO_PUBLIC_FIREBASE_STORAGE_HABILITADO true para mostrar la subida de imágenes (requiere el plan Blaze). Por defecto está desactivada

Sin las variables de Firebase, la app arranca en modo demostración con datos de ejemplo y cuentas locales. Con Firebase configurado no se cargan datos de ejemplo.

SQLite: persistencia local

La aplicación utiliza expo-sqlite. La base mrpatitas.db y sus tablas se crean automáticamente en el almacenamiento local de la aplicación. No hay que instalar un servidor SQL ni crear el archivo manualmente.

Código principal:

src/infraestructure/database/database.ts: inicializa SQLite, crea las tablas mascotas, citas, solicitudes y sync_outbox, y proporciona operaciones de persistencia.
src/infraestructure/services/: consulta SQLite y guarda los cambios de los Context.
src/presentation/store/: mantiene el estado visible de la interfaz y llama a los repositorios para persistir cambios.

En modo demostración (sin Firebase), al primer inicio se copian datos de ejemplo si las tablas están vacías. Con Firebase configurado, la app solo muestra datos reales. Los cambios se guardan localmente y siguen disponibles al reiniciar la aplicación. La cola sync_outbox registra los cambios pendientes de enviar a Firebase.

Firebase
Configuración
Entra a https://console.firebase.google.com/ y crea un proyecto.
Registra una aplicación web dentro del proyecto y copia su configuración.
Activa Authentication → Sign-in method → Email/Password.
Crea la base de Cloud Firestore. Cloud Storage requiere el plan Blaze (ver Limitaciones conocidas).
Completa en .env los valores EXPO*PUBLIC_FIREBASE*\* con la configuración de tu proyecto.
Publica en Firebase Console el contenido de firestore.rules (en Firestore → Reglas). Si activas Storage, publica también storage.rules.
Reinicia Expo para que lea las variables:
bash
npx expo start -c
Cuentas
Con Firebase: el inicio de sesión usa el correo de la cuenta. Toda cuenta nueva se crea con rol cliente. Para crear un administrador, cambia el campo rol a admin en el documento de esa cuenta en la colección usuarios, desde Firebase Console.
Sin Firebase (modo demostración):
Rol Usuario Contraseña
Administrador admin patitas123
Cliente usuario usuario123
Recuperación de contraseña

En el login, ¿Olvidaste tu contraseña? envía un correo de Firebase con un enlace para crear una nueva. Antes hay que escribir el correo en el primer campo. El mensaje es el mismo exista o no la cuenta, para no revelar qué correos están registrados.

Seguridad (reglas)
Cada registro lleva un campo ownerUid. Un cliente solo lee, crea, modifica y elimina los suyos. El administrador (rol: "admin" en usuarios) puede gestionarlos todos.
Al actualizar no se puede cambiar el dueño de un registro, por lo que nadie puede adueñarse de datos ajenos.
Quien se registra obtiene siempre el rol cliente y no puede cambiarlo por sí mismo.
Storage: cada usuario accede solo a su carpeta usuarios/{uid}/, con archivos de menos de 10 MB.
Las reglas están en firestore.rules y storage.rules.
Archivos de integración
src/infraestructure/firebase/config.ts: inicializa Firebase cuando existe configuración.
src/infraestructure/firebase/authFirebaseService.ts: registro, login, cierre, recuperación de contraseña y recuperación de sesión.
src/infraestructure/firebase/firestoreService.ts: guarda, elimina y descarga documentos remotos.
src/infraestructure/firebase/storageService.ts: carga un archivo y devuelve su URL. Desde Perfil se puede elegir una imagen y subirla a la carpeta privada del usuario (con Storage habilitado).
src/infraestructure/sync/syncService.ts: procesa la cola local sin duplicar documentos, usando el ID local como ID remoto.
src/infraestructure/sync/networkService.ts: comprueba la conectividad y reintenta cuando vuelve internet.

Las colecciones de Firestore usadas son usuarios, mascotas, citas y solicitudes.

Funcionamiento sin conexión y sincronización
Toda escritura se guarda primero en SQLite y, si hay Firebase, se anota en la cola sync_outbox.
Al iniciar sesión o cuando vuelve la conexión, syncService envía la cola a Firestore usando el ID local como ID del documento, así que un mismo registro nunca se duplica.
Después se descargan los datos de la nube. Reglas de conflicto:
Un registro con un cambio local pendiente no se pisa con la copia de la nube.
Lo que ya estaba sincronizado y se borró en la nube se borra también del dispositivo. Esto solo se hace si la respuesta vino del servidor y no de la caché.
La sesión se guarda en el dispositivo: la app se abre sin internet sin volver a pedir el login.
Una franja en las pantallas de lista avisa cuando no hay conexión o hay cambios pendientes de enviar.
API REST de demostración

La pantalla Servicios y precios → Probar consumo de API REST consulta el endpoint público https://dummyjson.com/products?limit=30. Muestra carga, errores y reintento. Es un catálogo genérico de demostración, no un catálogo veterinario real. Se puede reemplazar la URL base con EXPO_PUBLIC_API_BASE_URL.

Código principal:

src/infraestructure/api/apiClient.ts: petición HTTP y errores de respuesta.
src/infraestructure/services/catalogoService.ts: obtiene y tipa la lista de productos.
src/presentation/screens/CatalogoApiScreen.tsx: interfaz de carga, error y resultados.
Estructura principal
text
src/
├── app/ # Rutas y navegación Expo Router
├── domain/ # Entidades, reglas, casos de uso y contratos
├── infraestructure/
│ ├── api/ # Cliente REST
│ ├── database/ # SQLite y cola local de sincronización
│ ├── firebase/ # Authentication, Firestore y Storage
│ ├── sync/ # Conectividad y sincronización
│ ├── data/ # Datos iniciales de demostración
│ ├── repositories/ # Implementaciones de repositorios
│ └── services/ # Servicios de datos y catálogo REST
└── presentation/
├── components/ # Componentes reutilizables
├── screens/ # Pantallas
├── store/ # Context y reducers
├── hooks/ # Hooks personalizados
├── theme/ # Sistema de diseño
└── utils/ # Alertas y formato
Generar el APK y el AAB con EAS Build

El proyecto incluye eas.json con el perfil preview (APK de prueba) y production (AAB firmado).

Crea una cuenta en https://expo.dev e inicia sesión:
bash
npx eas-cli login
npx eas-cli whoami
Vincula el proyecto (solo la primera vez; agrega projectId y owner a app.json):
bash
npx eas-cli init
Sube las variables de entorno a EAS. El archivo .env no se sube a la nube porque está en .gitignore, y sin estas variables la app compilada arrancaría sin Firebase:
bash
npx eas-cli env:push preview --path .env
npx eas-cli env:push production --path .env
npx eas-cli env:list preview
Guarda los cambios en git (EAS compila a partir del último commit) y compila:
bash

# APK para instalar directamente en un celular

npx eas-cli build -p android --profile preview

# AAB firmado para distribución (Google Play)

npx eas-cli build -p android --profile production
Descarga el archivo desde el enlace que muestra la terminal o desde https://expo.dev → proyecto → Builds. En el celular, abre el .apk y permite instalar desde esa fuente.

El identificador de la app es com.mrpatitas.veterinaria y EAS administra la llave de firma. El número de versión interno sube solo en cada compilación (autoIncrement).

Nota: el APK generado con EAS incluye las librerías nativas para arm64-v8a (casi todos los celulares Android). Para ejecutar la app en un emulador de Windows (x86_64), usa la compilación local de la siguiente sección.

Compilación local para el emulador (Windows)

Requisitos: Android Studio con un emulador, Java 17 (con Java 24 o superior la compilación nativa falla) y una carpeta de proyecto sin espacios, paréntesis ni tildes en la ruta (por ejemplo C:\vet).

bash
set JAVA_HOME=C:\Program Files\Eclipse Adoptium\jdk-17...
set ANDROID_HOME=%LOCALAPPDATA%\Android\Sdk
set PATH=%JAVA_HOME%\bin;%PATH%
npm install
npx expo run:android --variant release

La primera compilación tarda entre 15 y 40 minutos. Compila las arquitecturas definidas en el plugin expo-build-properties de app.json (arm64-v8a y x86_64), por lo que el APK resultante funciona en celulares y en el emulador.

Limitaciones conocidas
Cloud Storage exige el plan Blaze de Firebase. Mientras el proyecto esté en Spark, la subida de imágenes está desactivada; el código y storage.rules están listos. Para activarla: pasar el proyecto a Blaze, activar Storage, publicar storage.rules y definir EXPO_PUBLIC_FIREBASE_STORAGE_HABILITADO=true.
El servicio REST es un catálogo público de demostración. La sincronización de datos se hace contra Firestore.
SQLite conserva los datos en el dispositivo: borrar los datos de la app o desinstalarla elimina su base local.
Los conflictos de edición simultánea desde varios dispositivos no se fusionan: un cambio local pendiente tiene prioridad sobre la copia de la nube.
Pruebas realizadas
[x] Instalación del APK en un celular real
[x] Instalación y ejecución en el emulador
[x] Descarga de los datos de Firebase al iniciar sesión
[x] Funcionamiento sin internet y sesión que se mantiene al reiniciar
[x] Creación de datos sin conexión y envío al volver internet
[x] Recuperación de contraseña con un correo real
[x] Un cliente no ve los registros de otro cliente

Integrantes
[Ariana Ortiz]
[Katiuska Rodriguez]
[Edwards Badajos]
Descargas
APK: [ENLACE A LA RELEASE DE GITHUB O A LA COMPILACIÓN EN EXPO]
Documento PDF: [ENLACE O RUTA]
