# 🛋️ XDECO - Tienda Virtual de Decoración y Mobiliario

Bienvenido al repositorio de **XDECO**, una plataforma de comercio electrónico orientada a la venta de artículos de decoración y mobiliario para el hogar. El sistema permite a los clientes explorar un catálogo de productos, gestionar su carrito de compras y realizar pagos en línea de forma segura, mientras que los administradores cuentan con un panel propio para gestionar productos, clientes, compras y mensajes de contacto.

## 🚀 Características Principales

- **Sistema de Autenticación:** Registro e inicio de sesión de usuarios con ASP.NET Core Identity, confirmación de cuenta por correo electrónico y manejo de roles.
- **Catálogo de Productos:** Visualización de productos con filtrado por categoría, ordenamiento por precio (menor a mayor y viceversa) y vista detallada de cada producto con sus dimensiones.
- **Carrito de Compras:**
  - Agregar y eliminar productos del carrito.
  - Contador de productos en tiempo real.
  - Historial de compras disponible en el perfil del usuario.
- **Pagos en Línea:**
  - Integración con la pasarela de pagos **Mercado Pago**.
  - Registro automático de la compra y sus productos al confirmarse el pago.
- **Panel de Administración:**
  - Acceso restringido mediante filtro de autorización exclusivo para administradores.
  - Gestión de clientes (listar, editar y eliminar).
  - Gestión de productos (listar, editar y eliminar).
  - Consulta de compras realizadas y de mensajes de contacto recibidos.
- **Contacto con Análisis de Sentimiento:** Los mensajes enviados por los clientes se clasifican automáticamente como *Positivos* o *Negativos* mediante un modelo de Machine Learning entrenado con **ML.NET**, y se notifica por correo electrónico.
- **Sección de Noticias:** Consumo de la API de **The New York Times** para mostrar noticias con búsqueda por palabra clave.
- **API REST Documentada:** Endpoints de productos y usuarios documentados con **Swagger**.

## 🛠️ Tecnologías Utilizadas

Esta aplicación fue construida utilizando herramientas modernas del ecosistema .NET para asegurar escalabilidad, seguridad y una experiencia de usuario fluida:

- **[ASP.NET Core 8 MVC](https://learn.microsoft.com/aspnet/core/mvc/overview):** Framework principal para el desarrollo web bajo el patrón Modelo-Vista-Controlador.
- **[C#](https://learn.microsoft.com/dotnet/csharp/):** Lenguaje base del proyecto, aplicando inyección de dependencias y servicios desacoplados.
- **[Entity Framework Core 8](https://learn.microsoft.com/ef/core/):** ORM para el acceso a datos y manejo de migraciones.
- **[PostgreSQL](https://www.postgresql.org/):** Base de datos relacional utilizada en producción (con soporte para SQLite en desarrollo).
- **[ASP.NET Core Identity](https://learn.microsoft.com/aspnet/core/security/authentication/identity):** Autenticación, autorización y gestión de roles.
- **[Mercado Pago SDK](https://www.mercadopago.com.pe/developers):** Procesamiento de pagos en línea.
- **[ML.NET](https://dotnet.microsoft.com/apps/machinelearning-ai/ml-dotnet):** Modelo de clasificación de texto para el análisis de sentimiento de los mensajes.
- **[Swagger (Swashbuckle)](https://swagger.io/):** Documentación interactiva de la API.
- **[Docker](https://www.docker.com/):** Contenerización de la aplicación para su despliegue.
- **Razor, HTML, CSS y JavaScript:** Construcción de vistas dinámicas y diseño responsivo.

## 🔌 Integraciones Externas (Resumen)

Además de la lógica propia de la tienda, el sistema se conecta con servicios externos que proporcionan:

- Procesamiento de pagos con Mercado Pago.
- Envío de correos electrónicos vía SMTP / MailerSend.
- Noticias en tiempo real a través de la API de The New York Times.

## ⚙️ Instalación y Despliegue Local

Para levantar este proyecto en tu entorno local:

1. Clona el repositorio e ingresa a la carpeta del proyecto:

```
git clone <url-del-repositorio>
cd USMP_XDECO
```

2. Configura en `appsettings.json` (o mediante *user secrets*) la cadena de conexión a la base de datos, las credenciales de correo y las claves de Mercado Pago.

3. Restaura las dependencias:

```
dotnet restore
```

4. Aplica las migraciones de la base de datos:

```
dotnet ef database update
```

5. Inicia la aplicación:

```
dotnet run
```

6. (Opcional) Ejecuta el proyecto con Docker:

```
docker build -t xdeco .
docker run -e PORT=8080 -p 8080:8080 xdeco
```

Una vez iniciada, la documentación de la API estará disponible en `/swagger`.

---

> *"Desarrollando soluciones innovadoras que transforman la experiencia de compra mediante la tecnología."*

### 👨‍💻 Autores

**Carlo Fabrizio Chavarría Rojas**<br>
Estudiante de Ingeniería de Computación y Sistemas<br>
Universidad de San Martín de Porres

**Marko Sebastián Orihuela Carrasco**<br>
Estudiante de Ingeniería de Computación y Sistemas<br>
Universidad de San Martín de Porres

**Elmer Adrián Castro Ortiz**<br>
Estudiante de Ingeniería de Computación y Sistemas<br>
Universidad de San Martín de Porres

**Jhonatan Gerard Oro Anticona**<br>
Estudiante de Ingeniería de Computación y Sistemas<br>
Universidad de San Martín de Porres
