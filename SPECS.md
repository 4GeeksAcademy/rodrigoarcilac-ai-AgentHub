# SPECS.md — Especificación de Producto y Diseño: AgentHub

## 1. Descripción del Producto
**AgentHub** es una plataforma SaaS orientada a que las empresas puedan alquilar agentes de Inteligencia Artificial (IA) preconfigurados[cite: 2]. Los administradores de la plataforma necesitan un panel interno para gestionar usuarios, controlar el estado de los agentes de IA activos, dar de alta y asociar habilidades (*skills*), supervisar las finanzas de los contratos de alquiler y depurar errores del sistema[cite: 2]. El usuario objetivo es un **administrador técnico o de operaciones** de AgentHub.

---

## 2. Stack Tecnológico y Restricciones
*   **Arquitectura:** Single Page Application (SPA) simulada en un único archivo `index.html` (utilizando clases de visualización condicional con JS vanilla) o páginas estáticas enlazadas[cite: 2].
*   **Estilos:** Tailwind CSS cargado exclusivamente vía CDN[cite: 1, 2]. Sin archivos CSS personalizados ni estilos en línea (`style="..."`)[cite: 2].
*   **Interactividad:** JavaScript Vanilla puro únicamente. Queda estrictamente prohibido el uso de frameworks (React, Vue, Angular), librerías (jQuery, Alpine.js) o herramientas de compilación/empaquetado (Vite, Webpack)[cite: 1].
*   **Persistencia:** Almacenamiento local mediante `localStorage` para recordar la preferencia del esquema de color (Modo Claro / Oscuro)[cite: 2].

---

## 3. Especificaciones Detalladas por Sección

### 3.1. Dashboard (Panel Principal)
1.  **Cuatro tarjetas de métricas:** Organizadas en una cuadrícula responsiva (mínimo $2 \times 2$ o adaptable a columnas individuales en móvil)[cite: 2]. Cada tarjeta cuenta con un icono descriptivo, una etiqueta clara y un valor representativo hardcodeado[cite: 2]:
    *   *Ingresos Totales (Este Mes):* $24,500 USD (borde sutil y acento de color verde).
    *   *Pérdida por Descuentos:* $1,200 USD (borde sutil y acento de color ámbar).
    *   *Agentes Activos:* 142 (borde sutil y acento de color índigo).
    *   *Agentes Fallando:* 3 (borde sutil y acento de color rojo).
2.  **Transiciones visuales y Hover:** Cada tarjeta de métrica experimenta una elevación suave mediante sombras y un desplazamiento vertical de `-4px` (`hover:-translate-y-1 transition-all duration-300`)[cite: 2].
3.  **Gráfico de Actividad Semanal:** Un contenedor de ancho completo situado debajo de las tarjetas de métricas que representa de manera simulada la actividad de los agentes mediante un borde discontinuo (`border-dashed`), fondo sutil, y una etiqueta textual perfectamente centrada[cite: 2].

### 3.2. Gestión de Usuarios
1.  **Tabla de Usuarios:** Una tabla estructurada que contiene al menos **5 filas de usuarios hardcodeados** mostrando: *Nombre*, *Email*, *Plan* y un badge visual de *Estado de Cuenta*[cite: 2].
2.  **Dropdown de Acciones contextuales (⋮):** Cada fila cuenta con un botón interactivo que despliega un menú flotante absoluto con las opciones "Ver detalle" y "Eliminar"[cite: 2]. Si se hace clic fuera del menú, este se cierra de inmediato[cite: 1].
3.  **Modal "Ver detalle":** Al elegir "Ver detalle", se activa un modal centrado con el backdrop oscuro de fondo[cite: 2]. El modal muestra el perfil detallado del usuario seleccionado y puede cerrarse tanto con un botón dedicado como haciendo clic en cualquier parte del backdrop gris[cite: 1, 2].

### 3.3. Gestión de Agentes
1.  **Listado de Agentes:** Tarjetas o filas para al menos **4 agentes de IA** con los campos de *Nombre*, *Propietario*, *Badge de Estado* (Activo, Inactivo, Fallando) y una lista colapsada de habilidades[cite: 2].
2.  **Habilidades Expandibles:** Por defecto, las skills asociadas a cada agente están ocultas[cite: 2]. Al hacer clic en el disparador ("Ver habilidades"), se despliegan hacia abajo usando transiciones suaves de altura y opacidad[cite: 2].
3.  **Modal "Configurar":** Al abrir el menú de acciones (`⋮`) y pulsar "Configurar", se abre un modal con un área de texto editable (`<textarea>`) que contiene el *System Prompt* del agente para simular cambios en caliente[cite: 2].

### 3.4. Skills (Catálogo)
1.  **Catálogo de Habilidades:** Una cuadrícula o listado con al menos **4 habilidades** disponibles en la plataforma (ej. *Navegación Web*, *Lector de Documentos*, *Integración de Calendario*, *Envío de Emails*), mostrando su nombre y una descripción corta[cite: 2].
2.  **Indicador de Uso:** Cada skill incluye un badge numérico que especifica con exactitud cuántos agentes la tienen habilitada actualmente en la plataforma[cite: 2].
3.  **Explicación en Panel:** Se añade una sección de alerta o bloque informativo superior que explica brevemente el rol de las "skills" y cómo expanden la capacidad operativa de la IA[cite: 2].

### 3.5. Contrataciones de Agentes
1.  **Tabla de Contratos:** Un listado de al menos **4 contratos de alquiler activos e históricos** mostrando *Cliente*, *Agente*, *Habilidades contratadas*, *Fechas de Inicio/Fin* y el *Monto Total pagado*[cite: 2].
2.  **Modal de Desglose de Precios:** Al pulsar "Ver detalle" en el dropdown de acciones, se despliega un modal que desglosa el coste base del agente y el precio individualizado de cada skill adjunta[cite: 2].

### 3.6. Log de Errores
1.  **Historial Técnico:** Vista de registros con *Timestamp*, *Nombre del agente*, *Tipo de error* y *Mensaje*[cite: 2].
2.  **Gravedad por Código de Colores:** Los registros se diferencian mediante badges de colores (Rojo: Crítico, Amarillo: Advertencia, Azul: Info)[cite: 2].
3.  **Botón de Resolución:** Menú contextual (`⋮`) con la opción "Marcar como resuelto" que altera la opacidad o tacha visualmente la línea del error seleccionado[cite: 2].

---

## 4. Inventario de Componentes UI Reutilizables
*   **Sidebar (Navegación):** Barra fija lateral izquierda con estado visual activo para identificar la sección actual[cite: 2].
*   **Metric Card:** Componente contenedor de estadísticas con hovers interactivos[cite: 2].
*   **Action Dropdown (⋮):** Elemento flotante absoluto con comportamiento de cierre por fuera (*clickaway*)[cite: 1, 2].
*   **Modal Overlay:** Capa de diálogo centrada con backdrop semitransparente difuminado[cite: 2].
*   **Status Badge:** Pastillas de colores de baja opacidad con texto de alto contraste para estados del sistema[cite: 2].
*   **Collapsible Container:** Acordeón con animaciones de transición CSS nativas para el renderizado de skills de los agentes[cite: 2].
*   **Theme Toggle:** Switch con icono Sol/Luna en la cabecera del panel[cite: 2].

---

## 5. Criterios de Aceptación
1.  **Persistencia del Tema:** El cambio entre modo claro y oscuro a través del toggle debe persistir usando `localStorage` tras recargar el navegador[cite: 2].
2.  **Cierre Dinámico de Modales:** Todos los modales deben poder cerrarse haciendo clic fuera del área del contenedor (en el backdrop)[cite: 1, 2] o mediante su respectivo botón "X".
3.  **Cierre Dinámico de Dropdowns:** Solo un menú de dropdown `⋮` puede estar abierto a la vez; al hacer clic en cualquier otra área de la página, el dropdown abierto debe cerrarse inmediatamente[cite: 1].
4.  **Transiciones en Acordeón:** La apertura de las skills debe durar un mínimo de 200ms usando animaciones de transición fluidas en CSS[cite: 2].