# Contexto del Proyecto: AgentHub (Panel de Administración)

## 1. Descripción General
**AgentHub** es una plataforma SaaS diseñada para que las empresas alquilen agentes de Inteligencia Artificial (IA). Estos agentes son asistentes inteligentes preconfigurados que pueden equiparse con múltiples habilidades (*skills*) — como navegación web, lectura de documentos o gestión de calendarios — y ser desplegados para realizar tareas de negocio específicas.

Este proyecto consiste en el desarrollo de un **prototipo frontend de alta fidelidad para el Panel de Administración Interno** de AgentHub. El objetivo es proporcionar al equipo fundador y a los desarrolladores backend una interfaz completamente funcional en el cliente (HTML/Tailwind/JS) para validar flujos de usuario, diseño visual, responsividad y experiencia de administración antes de la integración con la base de datos real.

---

## 2. Alcance del Prototipo (MVP)
El prototipo debe ser una SPA (*Single Page Application*) simulada o una estructura multi-página estática altamente interactiva que contemple:
*   **Diseño Visual:** Interfaz moderna, limpia, profesional y responsiva usando Tailwind CSS.
*   **Modo Claro / Oscuro:** Un toggle global persistente en la barra superior que cambie el tema del panel usando las clases `dark:` de Tailwind.
*   **Navegación Lateral Persistente:** Menú de navegación accesible en todo momento para alternar de manera fluida entre las 6 secciones principales.
*   **Interacciones Dinámicas en el Cliente (JS plano / Alpine.js):**
    *   Apertura y cierre de modales (con soporte para cerrar al hacer clic en el backdrop o presionar `Esc`).
    *   Dropdowns de acciones contextuales (menú `⋮`) que se posicionen y cierren correctamente.
    *   Secciones colapsables con transiciones suaves (ej. lista de skills de los agentes).
    *   Simulación de estados activos, inactivos y de error.

---

## 3. Secciones del Panel de Administración

### 3.1. Dashboard (Panel Principal)
*   **Tarjetas de Métricas (KPIs):**
    1.  *Ingresos Totales:* Ingresos acumulados del mes en curso.
    2.  *Pérdida por Descuentos:* Fugas o reducciones de ingresos asociadas a cupones y promociones.
    3.  *Agentes Activos:* Total de agentes actualmente en ejecución entre todos los clientes.
    4.  *Agentes Fallando:* Cantidad de agentes con estados anómalos o de error crítico.
*   **Gráfico de Actividad Semanal:** Un área reservada (*placeholder* o gráfico interactivo con librerías como Chart.js / ApexCharts) que visualice la actividad y el uso de los agentes a lo largo de la semana.

### 3.2. Gestión de Usuarios
*   **Tabla de Usuarios:** Lista de clientes registrados mostrando *Nombre*, *Email*, *Plan de Suscripción* y *Estado de la Cuenta*.
*   **Acciones (⋮):**
    *   *Ver detalle:* Abre un modal overlay con el registro, historial de pagos, fecha de registro y uso de la plataforma por parte de ese usuario.
    *   *Eliminar:* Acción simulada con confirmación visual.

### 3.3. Gestión de Agentes
*   **Listado de Agentes:** Visualiza todos los agentes de IA creados en la plataforma.
*   **Campos Clave:** *Nombre del Agente*, *Propietario (Usuario/Empresa)*, *Estado* (Activo / Inactivo / Fallando con código de color).
*   **Skills Colapsables:** Las skills asociadas a cada agente están ocultas por defecto. Un botón disparador revela la lista de skills mediante un efecto de acordeón suave.
*   **Acciones (⋮):**
    *   *Configurar:* Abre un modal que muestra y permite simular la edición del **Prompt de Sistema** original del agente (instrucciones base de la IA).
    *   *Eliminar:* Eliminación lógica/simulada.

### 3.4. Catálogo de Skills (Habilidades)
*   **Definición:** Sección dedicada a gestionar las capacidades que pueden ser acopladas a los agentes (ej. *Web Scraping, Gmail Integration, PDF Reader, Calendar Management*).
*   **Explicación Contextual:** Un bloque informativo superior que explica al administrador qué es una "skill" y cómo afecta a la tarificación o límites del agente.
*   **Campos:** *Nombre*, *Descripción Corta*, e *Indicador numérico* de cuántos agentes tienen habilitada esta skill.
*   **Acciones (⋮):** *Ver detalle* (modal con detalles técnicos/APIs requeridas) y *Eliminar*.

### 3.5. Contrataciones de Agentes (Suscripciones/Alquileres)
*   **Tabla de Contratos:** Historial y estado actual del alquiler de agentes por parte de las empresas.
*   **Campos:** *Cliente*, *Agente Alquilado*, *Skills Contratadas*, *Rango de Fechas* (Inicio y Fin), y *Monto Total*.
*   **Acciones (⋮):**
    *   *Ver detalle:* Abre un modal con el desglose pormenorizado del costo del contrato (precio base del agente + precios individuales de cada skill contratada).

### 3.6. Log de Errores
*   **Registro Técnico:** Historial de fallos del sistema o de ejecución de agentes de IA en tiempo real.
*   **Campos:** *Timestamp (Fecha y hora exacta)*, *Nombre del Agente*, *Tipo de Error* y *Descripción Breve*.
*   **Clasificación Visual:** Badges de colores según la gravedad (ej. Crítico: Rojo, Advertencia: Amarillo, Info: Azul).
*   **Acciones (⋮):**
    *   *Ver detalle:* Abre un modal con el *Stack Trace* (traza completa del error) para facilitar la depuración técnica.
    *   *Marcar como resuelto:* Cambia el estado visual del error en la lista.

---

## 4. Requisitos No Funcionales y Experiencia de Usuario (UX)
*   **Persistencia:** El estado de cambio de modo (claro/oscuro) debe guardarse en `localStorage` para persistir entre recargas del navegador.
*   **Accesibilidad:** Uso correcto de etiquetas HTML semánticas (`<nav>`, `<main>`, `<aside>`, `<header>`, `<table>`) y atributos `aria-*` básicos para el estado de modales y menús desplegables.
*   **Transiciones Animadas:** Efectos de transición en el hover de los botones, la apertura de modales, la expansión de menús y el cambio de tema.