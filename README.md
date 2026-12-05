<div align="center">

# Panadería POS

**Punto de venta web con kiosco de autoservicio y pedidos mediante QR.**

<img src="https://img.shields.io/badge/Prototipo-A16207?style=flat-square" alt="Prototipo">
<img src="https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white" alt="React">
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite">
<img src="https://img.shields.io/badge/Tailwind%20CSS-0891B2?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Firebase-DD7B16?style=flat-square&logo=firebase&logoColor=white" alt="Firebase">
<img src="https://img.shields.io/badge/QR-475569?style=flat-square" alt="QR">

[Funcionalidades](#funcionalidades) · [Flujo](#flujo-del-sistema) · [Instalación](#instalación-y-ejecución) · [Rutas](#rutas-principales)

</div>

---

## Acerca del proyecto

Panadería POS App es una aplicación web desarrollada con **React** que simula un sistema completo de punto de venta para cafeterías o panaderías.

Los clientes generan pedidos desde un kiosco mediante código QR, y los cajeros los procesan desde un panel de administración con opciones de edición, gestión de productos, empleados y generación de tickets.

> [!NOTE]
> Prototipo de punto de venta integrado con Firebase Firestore. Los pagos en línea no forman parte del alcance documentado.

---

## Funcionalidades

### Módulo Cliente (Kiosco)
- Visualización de productos disponibles
- Carrito de compra dinámico
- Generación de código QR con el pedido
- Interfaz simple tipo kiosco
### Módulo Administrador (POS)
- Login de empleados
- Escaneo de QR para cargar pedidos automáticamente
- Venta manual sin necesidad de QR
- Edición del carrito en tiempo real
- Cálculo automático de subtotal, IVA y total
- Generación e impresión de ticket
- Registro de ventas en Firebase
- Soporte para imágenes por URL
### Gestión de Productos
- Alta, edición, activación y desactivación de productos
### Gestión de Empleados
- Alta, edición, activación y desactivación de empleados
---

## Flujo del sistema

```mermaid
flowchart LR
  A[Cliente elige productos] --> B[Carrito y QR]
  B --> C[Caja escanea pedido]
  C --> D[Revisión y cobro]
  D --> E[Registro de venta]
  E --> F[Ticket]
```

---

## Tecnologías

| Categoría   | Tecnología                        |
|-------------|-----------------------------------|
| Frontend    | React, Vite, TailwindCSS          |
| Enrutamiento | React Router                     |
| QR          | html5-qrcode                      |
| Estado      | Context API                       |
| Backend     | Firebase                          |

---
## Firebase

La aplicación utiliza Firebase Firestore como base de datos en tiempo real.

Colecciones utilizadas:

- `products` → productos del sistema
- `employees` → usuarios administrativos
- `sales` → registro de ventas
---

## Arquitectura del proyecto

```
src/
├── pages/
│   ├── client/        # Interfaz de usuario (kiosco)
│   └── admin/         # Panel de administración (POS)
│
├── components/        # Componentes reutilizables
├── layouts/           # Layouts (AdminLayout)
├── context/           # Estado global (StoreContext)
├── services/          # Backend real con Firebase (Firestore)
│
└── app/
    └── router.jsx     # Configuración de rutas
```

---

## Instalación y ejecución

```bash
# 1. Clonar el repositorio
git clone https://github.com/AILC03/Proyecto-Kiosco-Panaderia.git

# 2. Entrar al proyecto
cd Proyecto-Kiosco-Panaderia

# 3. Instalar dependencias
npm install

# 4. Ejecutar servidor de desarrollo
npm run dev
```

---
## Acceso desde un teléfono con ngrok
Después de iniciar Vite:
```bash
npm run dev
```
Para usar este software desde un dispositivo móvil tendremos que usar Ngrok. Abriremos otra terminal y escribiremos el comando :
```bash
# N corresponde a el puerto en el que esta corriendo
npx ngrok http N 
```
Abre la URL HTTPS de **Forwarding** desde el dispositivo móvil. Utiliza datos de prueba y cierra el túnel al finalizar. 

---
## Rutas principales

| Módulo       | Ruta           |
|--------------|----------------|
| Cliente      | `/client/menu` |
| Administrador | `/admin/login` |

---

## Acceso de prueba

Configura un empleado de demostración en una instancia de Firebase destinada a pruebas y utiliza sus credenciales al iniciar sesión. No publiques contraseñas en el repositorio.

---

## Autenticación

Login básico para administradores con validación por número de empleado y contraseña validación contra Firebase (colección `employees`).

---

## Roadmap

- [x] Historial de ventas
- [x] Integración con Firebase
- [x] Base de datos real con Firebase
- [x] Reportes de ventas
- [ ] Integración con pagos
- [x] Generación de tickets en PDF
---

## Propósito del proyecto

Desarrollado como práctica de:

- Arquitectura frontend escalable
- Manejo de estado global con Context API
- Simulación de sistemas reales (POS)
- Integración de hardware (cámara / QR)
- UX tipo aplicación comercial
---

## Autor

**Ángel Iván López Calvillo**

