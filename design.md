# Especificación de Diseño: AgentHub (Panel de Administración)

## 1. Dirección de Diseño e Identidad Visual
AgentHub requiere una estética **tecnológica, limpia, modular y altamente legible**. La interfaz debe proyectar robustez y control operativo, permitiendo a los administradores diagnosticar problemas en segundos.

### 1.1. Paleta de Colores
*   **Modo Claro:**
    *   *Fondo Principal:* `#F8FAFC` (Slate 50)
    *   *Fondo de Contenedores/Tarjetas:* `#FFFFFF`
    *   *Texto Principal:* `#0F172A` (Slate 900)
    *   *Texto Secundario:* `#475569` (Slate 600)
    *   *Bordes/Líneas divisorias:* `#E2E8F0` (Slate 200)
*   **Modo Oscuro:**
    *   *Fondo Principal:* `#0F172A` (Slate 900)
    *   *Fondo de Contenedores/Tarjetas:* `#1E293B` (Slate 800)
    *   *Texto Principal:* `#F8FAFC` (Slate 50)
    *   *Texto Secundario:* `#94A3B8` (Slate 400)
    *   *Bordes/Líneas divisorias:* `#334155` (Slate 700)
*   **Colores de Acento y Estado:**
    *   *Primario (Marca):* Indigo/Violeta (`#6366F1` / Violet 500) - Usado para botones principales, toggles activos y elementos destacados.
    *   *Éxito / Activo:* Esmeralda (`#10B981` / Emerald 500)
    *   *Advertencia / En Espera:* Ámbar (`#F59E0B` / Amber 500)
    *   *Peligro / Fallando / Error:* Rosa/Rojo (`#EF4444` / Red 500)

---

## 2. Tipografía y Jerarquía
*   **Familia Tipográfica:** Inter o system-ui (Sans-serif limpia de alta legibilidad en pantallas).
*   **Escala de Tamaños:**
    *   *Títulos de Sección (h1):* `1.5rem / 24px` (Semibold/Bold)
    *   *Títulos de Tarjetas/Subsecciones (h2):* `1.125rem / 18px` (Medium/Semibold)
    *   *Texto Base (body/tablas):* `0.875rem / 14px` (Regular)
    *   *Metadatos/Badges:* `0.75rem / 12px` (Medium)

---

## 3. Layout y Estructura de Páginas
El diseño utiliza una grilla persistente de dos columnas principales:
1.  **Sidebar de Navegación (Columna Izquierda, 260px fija):**
    *   Fondo contrastado (ej. Slate 900 en modo claro para un look profesional, o Slate 800 en modo oscuro).
    *   Logotipo de AgentHub en la parte superior.
    *   Lista de enlaces verticales con iconos minimalistas (Heroicons) y micro-interacciones hover.
    *   Indicador visual de sección activa (borde lateral izquierdo morado u opacidad de fondo).
2.  **Contenedor de Contenido Principal (Columna Derecha, Flexible con scroll independiente):**
    *   **Barra Superior (Header):**
        *   Título de la sección actual.
        *   Toggle de Modo Claro/Oscuro (Iconos de Sol/Luna con animación slider).
        *   Avatar de Administrador con menú desplegable rápido.
    *   **Área de Trabajo:** Padding generoso (`p-6` o `p-8`) estructurado mediante flexbox y CSS grid para tarjetas y tablas.

---

## 4. Componentes y Patrones UI Reutilizables

### 4.1. Tarjetas de Métricas (Dashboard)
*   Estructura: Icono ilustrativo de fondo desaturado + Título de métrica + Valor principal en negrita + Tendencia (opcional, ej. `+12% este mes`).
*   Hover: Sutil traslación vertical hacia arriba (`transform -translate-y-0.5 transition-all`) y sombra ligera.

### 4.2. Tablas de Datos (Usuarios, Contratos, Errores)
*   Diseño "Frameless" o en tarjeta integrada.
*   Alineación: Texto a la izquierda, números/precios a la derecha, acciones a la derecha.
*   Interactividad: Hover de fila (`hover:bg-slate-50/50` o `dark:hover:bg-slate-700/30`).
*   Dropdown de Acciones (`⋮`): Posicionamiento absoluto, z-index alto, sombra pesada (`shadow-xl`) y bordes ligeramente redondeados.

### 4.3. Acordeones de Habilidades (Gestión de Agentes)
*   Un botón disparador compacto ("Ver Skills" con flecha rotativa `chevron`).
*   La sección de contenido expandible utiliza clases de transición de altura máxima (`max-h-0` a `max-h-screen`) y opacidad para evitar saltos bruscos de renderizado.

### 4.4. Modales (Overlays)
*   **Backdrop:** Fondo oscuro semitransparente (`bg-slate-900/50 backdrop-blur-sm`).
*   **Contenedor de Modal:** Centrado en pantalla, entrada animada de escala (`scale-95` a `scale-100`), ancho máximo acotado por caso de uso (ej. `max-w-lg` o `max-w-2xl`).
*   **Botones de Cierre:** Botón "X" en esquina superior derecha y un botón secundario "Cerrar" en el pie. Soporte para cerrar al hacer clic en el fondo gris del backdrop.

### 4.5. Badges de Estado
*   Esquinas muy redondeadas (`rounded-full`).
*   Fondo de opacidad ultra-baja (10%) y texto saturado del color del estado correspondiente para maximizar legibilidad y estética moderna.

---

## 5. Animaciones y Microinteracciones
*   **Transición de Tema:** Clases de transición globales para color de fondo y texto (`transition-colors duration-300`).
*   **Interacciones de Botón:** Escalamiento discreto al hacer clic (`active:scale-95`).
*   **Menús Desplegables:** Efecto fade-in y slide-down corto al activarse.