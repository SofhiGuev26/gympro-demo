<div align="center">

# 🏋️ GymPro — Sistema de Gestión de Gimnasios

**Plataforma SaaS moderna para la administración integral de gimnasios multi-sede**

[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![Status](https://img.shields.io/badge/Estado-MVP%20Funcional-00E676?style=for-the-badge)]()
[![Demo](https://img.shields.io/badge/▶%20Demo%20en%20Vivo-00E676?style=for-the-badge&logo=google-chrome&logoColor=white)](https://SofhiGuev26.github.io/gympro-demo/)

<br>

### 👉 [Probar Demo en Vivo](https://SofhiGuev26.github.io/gympro-demo/) 👈

*Funciona directamente en el navegador — sin instalación*

</div>

---

## 📋 Sobre el Proyecto

GymPro es una plataforma web de alto rendimiento diseñada para migrar sistemas de gestión de gimnasios obsoletos a una solución moderna, intuitiva y comercializable. Con un enfoque *Apple-style* — limpio, minimalista y funcional — el sistema permite administrar socios, profesores, planes, clases, finanzas y control de acceso desde cualquier dispositivo.

Orientado a gimnasios con una o múltiples sedes, centraliza la operación completa del negocio en una interfaz mobile-first con soporte para modo oscuro/claro, sistema de pagos integrado con MercadoPago, control de acceso por DNI/QR y un portal de autoservicio para socios.

---

## 📊 Métricas

<div align="center">

| Métrica | Valor |
|---------|-------|
| 📦 **Módulos Core** | 8 |
| 👥 **Roles de Usuario** | 2 (Admin + Socio) |
| 🏢 **Multi-sede** | ✅ Ilimitadas |
| 📱 **Responsive** | Mobile-first |
| 🌗 **Temas** | Dark + Light |
| 🔐 **Métodos de Acceso** | 2 (DNI + QR) |
| 💳 **Métodos de Pago** | 4 |
| ⚡ **Tiempo de Carga** | < 2s |
| 📄 **Líneas de Código** | ~3.500 |
| 🎨 **Componentes UI** | 45+ |

</div>

---

## 🛠️ Stack Tecnológico

```
Frontend       React 18.3 + Vite 5.4
Estilos        CSS-in-JS dinámico con soporte de temas
Gráficos       SVG nativo (iconos, QR, charts — zero dependencias)
Persistencia   localStorage con hook reactivo personalizado
Runtime        Node.js 18+
```

---

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│                      CLIENTE (Browser)                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌────────────┐   ┌────────────┐   ┌──────────────────┐   │
│  │ Selector   │   │   Panel    │   │   Portal del     │   │
│  │  de Sede   │──▶│   Admin    │   │     Socio        │   │
│  └────────────┘   └─────┬──────┘   └────────┬─────────┘   │
│                         │                    │              │
│       ┌─────────────────┼────────────────────┤              │
│       │                 │                    │              │
│  ┌────▼─────┐   ┌──────▼──────┐   ┌────────▼────────┐    │
│  │Dashboard │   │   Gestión   │   │  Self-Service   │    │
│  │ Métricas │   │    CRUD     │   │ Clases / Pagos  │    │
│  │ Alertas  │   │  Completo   │   │  Perfil / QR    │    │
│  └──────────┘   └──────┬──────┘   └────────┬────────┘    │
│                        │                    │              │
│              ┌─────────▼────────────────────▼─────────┐   │
│              │       Estado Global (React Hooks)       │   │
│              │      useStore() ←→ localStorage         │   │
│              └────────────────────────────────────────┘   │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                  Roadmap — Producción                       │
│                                                             │
│  Next.js → API REST → PostgreSQL → Clerk Auth              │
│  MercadoPago API → WhatsApp Business → AWS S3              │
│  Vercel Deploy → Multi-tenant SaaS                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## ✨ Highlights

| | Feature | Detalle |
|---|---------|---------|
| 🏢 | **Multi-Sede Nativo** | Sedes ilimitadas con datos independientes, clases y profesores asignados, finanzas segregadas — todo desde un login único |
| 💳 | **Flujo de Pagos Completo** | 3 pasos (Plan → Método → Confirmación) con Efectivo, Transferencia, Tarjeta y MercadoPago. Registro automático en Finanzas |
| 🔐 | **Identidad DNI + QR** | QR determinístico por DNI, válido en todas las sedes. Doble método de acceso con validación instantánea de cuota |
| 👤 | **Portal de Autogestión** | El socio se inscribe/cancela clases, paga su plan, consulta WODs y actualiza su perfil sin depender del staff |

---

## 📸 Capturas

<details>
<summary><strong>🖥️ Click para ver todas las capturas</strong></summary>

<br>

### Selector de Sede
![Sede Selector](screenshots/01_sede_selector.png)

### Dashboard Administrativo
![Dashboard](screenshots/02_dashboard.png)

### Gestión de Socios (semáforo de estados)
![Socios](screenshots/03_socios.png)

### Planes Configurables
![Planes](screenshots/06_planes.png)

### Actividades / WODs del Día
![Actividades](screenshots/07_actividades.png)

### Control de Acceso por DNI
![Acceso](screenshots/10_acceso_dni.png)

### Portal del Socio
![Portal](screenshots/12_portal_inicio.png)

### Modo Claro
![Light Mode](screenshots/16_modo_claro.png)

</details>

---

## 🧩 Módulos del Sistema

| Módulo | Descripción |
|--------|-------------|
| **Dashboard** | Métricas en tiempo real: ingresos, socios, profesores, clases. Alertas de vencimiento |
| **Socios** | Alta, edición, baja, búsqueda por nombre/DNI, filtro por estado, carga de foto, historial de pagos |
| **Profesores** | Gestión de instructores con disciplinas, asignación por sede, foto de perfil |
| **Planes** | Creación libre de planes con precio, duración, beneficios y color. Pase Diario incluido |
| **Actividades** | Publicación de WODs, rutinas de musculación, circuitos HIIT, secuencias de yoga |
| **Finanzas** | Ingresos/egresos por sede con filtros. Corrección de pagos erróneos |
| **Clases** | Horarios, profesor asignado, capacidad configurable, cupos en tiempo real |
| **Acceso** | Validación por DNI o QR con registro de entradas y resultado visual |

---

<div align="center">

### 🚀 [Probar Demo en Vivo](https://SofhiGuev26.github.io/gympro-demo/)

Desarrollado con React + Vite | Diseño Apple-style | Mobile-first

</div>
