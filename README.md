# MiDineroIA

Finanzas personales por chat. Escribes "gasté $12 en uber" o subes la foto de una factura, y la IA prepara el gasto con su monto, comercio, categoría y fecha. Tú solo confirmas.

[![Animación del recorrido de una factura entre la app, la API, el almacenamiento, el OCR, la IA y la base de datos](docs/img/recorrido.gif)](https://nestor-adonay-rodriguez-alberto.github.io/MiDineroIA-Frontend/)

**[Abrir el diagrama interactivo](https://nestor-adonay-rodriguez-alberto.github.io/MiDineroIA-Frontend/)**: cinco recorridos paso a paso, con explicación fácil o detalle técnico, más los endpoints y el modelo de datos.

## Qué puedes hacer

- **Registrar por chat**, con lenguaje natural y expresiones salvadoreñas.
- **Subir una factura** en JPG, PNG o WEBP, de hasta 5 MB.
- **Revisar antes de guardar**: ningún gasto cuenta hasta que lo confirmas, y puedes editarlo.
- **Ver tu mes** en el dashboard: saldo, ingresos, egresos y distribución de gastos.
- **Fijar presupuestos** por categoría, desde el dashboard o desde el chat.
- **Instalarla en el teléfono**, porque es una PWA.

| Iniciar sesión | Dashboard | Registrar una factura |
|---|---|---|
| ![Pantalla de inicio de sesión](docs/img/login.png) | ![Dashboard con saldo, ingresos y egresos](docs/img/dashboard.png) | ![Chat con una factura y el gasto por confirmar](docs/img/registrar.png) |

*Las capturas usan datos ficticios.*

## Cómo funciona

1. La app envía el mensaje o la foto a la API, junto con el token de la sesión.
2. Si hay foto, la API la guarda en Azure Blob Storage y Azure Computer Vision extrae el texto.
3. Claude recibe ese texto, nunca la foto, y devuelve los datos ordenados.
4. La API guarda el gasto sin confirmar en SQL Server.
5. Al confirmarlo, el gasto se suma al dashboard.

## Tecnologías

| Parte | Tecnologías |
|---|---|
| Frontend (este repositorio) | Angular 20, TypeScript, RxJS, Angular Material, Sass, PWA |
| [Backend](https://github.com/Nestor-Adonay-Rodriguez-Alberto/MiDineroIA-Backend) | Azure Functions v4, .NET 8, Entity Framework Core 8 |
| Datos | SQL Server, Azure Blob Storage |
| Inteligencia artificial | Claude Haiku 4.5, Azure Computer Vision (Read v3.2) |
| Seguridad | JWT y BCrypt |

## Ejecutar en local

Necesitas Node.js compatible con Angular 20 y el [backend](https://github.com/Nestor-Adonay-Rodriguez-Alberto/MiDineroIA-Backend) corriendo en `http://localhost:7071`.

```bash
git clone https://github.com/Nestor-Adonay-Rodriguez-Alberto/MiDineroIA-Frontend.git
cd MiDineroIA-Frontend
npm ci --legacy-peer-deps
npx ng serve --configuration local
```

Abre `http://localhost:4200`.

> Usa siempre `--configuration local`. Sin esa opción, la app se conecta a la API publicada en Azure.

## Estructura

```text
src/app/
├── core/        guards, interceptors, modelos y servicios
├── login/       inicio de sesión
├── register/    creación de cuenta
├── dashboard/   resumen del mes y presupuestos
├── registrar/   chat y facturas
└── profile/     perfil
docs/            diagrama interactivo e imágenes de este README
```

## Autor

[Nestor Rodriguez](https://github.com/Nestor-Adonay-Rodriguez-Alberto)
