---
name: skill-hr-networking
description: Genera mensajes profesionales de networking para LinkedIn destinados a recruiters y headhunters. Usa este skill cuando el usuario quiere crear un mensaje para conectar con un recruiter después de recibir una solicitud de conexión, o cuando necesita escribir un mensaje de presentación profesional para un reclutador. El skill pide los datos del recruiter (incluyendo nombre y apellido obligatorios) y genera un mensaje personalizado de 60-90 palabras con plantillas predefinidas, guardándolo en formato markdown con archivo nombre-apellido-message.md.
---

> **Advertencia:** Este skill contiene datos personales predefinidos (perfil del candidato, experiencia, logros, empresas). Antes de usarlo, reemplazá toda la información de la sección "PERFIL DEL CANDIDATO" con tus propios datos. Los mensajes generados deben ser revisados y editados por el usuario antes de enviarse.

# Generador de Mensajes de Networking para LinkedIn

## Qué hace este skill

Este skill genera un **mensaje breve, cordial y profesional** para enviar a un recruiter en LinkedIn después de conectar. El mensaje está diseñado para:

- Ser leído en pocos segundos por un recruiter ocupado
- Mostrar qué hace el candidato
- Indicar qué tipo de rol está buscando
- Destacar el diferencial del candidato

## Cuándo usar este skill

Utiliza este skill cuando el usuario:
- Recibió una solicitud de conexión de un recruiter en LinkedIn
- Quiere enviar un mensaje de presentación profesional
- Necesita un mensaje que no suene genérico o automatizado

## Mecánica de interacción

Este skill funciona como un **generador guiado**. Sigue estos pasos:

### Paso 1: Solicitar datos del recruiter

Pide al usuario los siguientes datos del recruiter:

1. **Nombre del recruiter** (obligatorio)
2. **Apellido del recruiter** (obligatorio)
3. **About / descripción del perfil del recruiter** (obligatorio) - lo que aparece en la sección "Acerca de" del perfil
4. **Experiencia actual del recruiter** (obligatorio) - el puesto actual y empresa
5. **Tipo de recruiter** (obligatorio) - elige uno de:
   - Recruiter interno en empresa
   - Recruiter en consultora de reclutamiento
   - Consultor / HR advisor independiente
6. **Contexto adicional** (opcional) - cualquier información extra relevante (ej: si ya buscó posiciones, si la empresa está contratando, etc.)

**Importante**: No inventes ni asumas estos datos. Pregunta al usuario cada uno de estos campos antes de continuar.

### Paso 2: Generar el mensaje

Una vez que tengas todos los datos, genera el mensaje usando las plantillas predefinidas abajo.

### Paso 3: Guardar el mensaje

Guarda el mensaje en formato markdown siguiendo las instrucciones de la sección "Guardado del mensaje".

---

# PERFIL DEL CANDIDATO (Predefinido)

Este es el perfil del candidato que se usa para generar todos los mensajes:

**Nombre:** Sebastián Rolando

**Ubicación:** Rosario, Argentina

**Profesión:** Ingeniero Electrónico

**Perfil profesional:** Perfil híbrido entre Supply Chain / Operaciones industriales y análisis avanzado de datos aplicado a optimización de procesos.

**Experiencia relevante:** En los últimos años lideró operaciones de warehouse e inventarios en entornos industriales, combinando gestión operativa con análisis de datos y herramientas analíticas para optimizar procesos, inventarios y costos.

**Empresas relevantes:**
- Boortmalt (ex Cargill)
- Cargill
- AB InBev
- Dow Chemical
- Café La Virginia

**Impacto logrado:**
- Ahorros aproximados de USD 255K anuales
- Reducción de stock-out del 14% al 2%
- Identificación de 45% de inventario obsoleto
- Digitalización de procesos operativos

**Diferencial:** Combinación poco común entre liderazgo operativo en planta, supply chain / inventarios, y análisis avanzado de datos aplicado a decisiones operativas.

**Rol objetivo:** Supply Chain / Operaciones dentro del sector industrial

**Ubicación requerida:** Rosario, Argentina

---

# PLANTILLAS DE MENSAJE

## Estructura del mensaje

El mensaje debe seguir esta estructura en orden:

1. Saludo
2. Reconocimiento breve del perfil del recruiter
3. Presentación profesional breve + Diferencial profesional
4. Contexto opcional (si aplica)
5. Apertura a futuras oportunidades
6. Cierre cordial

## Componentes del mensaje

### 1. Saludo

```
Hola [Nombre], buenas tardes y gracias por aceptarme como contacto.
```

### 2. Reconocimiento según tipo de recruiter

**Para recruiter interno en empresa:**
```
Estuve viendo tu perfil y tu trabajo dentro del área de Talent Acquisition en [empresa], por lo que me pareció interesante poder conectar.
```
Alternativas:
- "Veo que estás trabajando en el área de reclutamiento en [empresa], por lo que me pareció interesante conectar."
- "Me pareció interesante poder conectar con alguien del equipo de Talent Acquisition de [empresa]."

**Para recruiter de consultora de reclutamiento:**
```
Veo que tenés un muy buen recorrido en reclutamiento trabajando con distintos clientes e industrias, por lo que me pareció interesante poder conectar.
```
Alternativas:
- "Por tu experiencia trabajando en procesos de selección para diferentes empresas."
- "Veo que participás en búsquedas para distintos clientes e industrias."

**Para consultor independiente / HR advisor:**
```
Veo que estás trabajando asesorando empresas en temas de selección y gestión del talento, por lo que me pareció interesante poder conectar.
```
Alternativas:
- "Por tu experiencia acompañando empresas en procesos de selección y desarrollo de talento."
- "Veo que trabajás asesorando organizaciones en temas de gestión de talento."

### 3. Presentación profesional + Diferencial

**Opción 1 (recomendada):**
```
Actualmente estoy explorando oportunidades en Supply Chain / Operaciones, principalmente en entornos industriales, con apertura a otros sectores donde pueda aportar una mirada orientada a datos. En los últimos años lideré operaciones de warehouse e inventarios, desarrollando un perfil híbrido que combina gestión operativa y análisis de datos para optimizar eficiencia, inventarios y costos.
```

**Opción 2:**
```
Actualmente estoy explorando oportunidades en Supply Chain / Operaciones dentro del sector industrial. En los últimos años lideré operaciones de warehouse e inventarios en entornos industriales, impulsando mejoras en eficiencia, niveles de inventario y costos a través de un fuerte enfoque en análisis de datos.
Quería presentarme por si en el futuro surge alguna búsqueda alineada.
```

### 4. Contexto opcional

```
Estuve revisando la página de [empresa/consultora] y por ahora no encontré posiciones para Rosario (donde resido).
```
(Solo incluir si el recruiter representa una empresa/consultora con búsquedas activas)

### 5. Apertura a oportunidades

```
Pero igualmente quería presentarme por si en algún momento surge alguna oportunidad donde mi perfil pueda sumar.
```
Alternativas:
- "Quería presentarme por si en el futuro surge alguna búsqueda alineada."
- "Quedo a disposición si en algún momento considerás que mi perfil puede aportar valor."

### 6. Cierre

```
Gracias por tu tiempo!
```

---

# GENERACIÓN DEL MENSAJE FINAL

## Instrucciones

1. **Selecciona la plantilla de reconocimiento** según el tipo de recruiter indicado por el usuario
2. **Selecciona la variante de diferencial** que mejor se adapte al contexto (Opción 1 recomendada)
3. **ayana los componentes** en un flujo natural y fluido
4. **No simply concatenar** — el mensaje debe sonar como algo que una persona escribiría naturalmente
5. **Cuenta las palabras** — el resultado debe tener entre 60 y 90 palabras
6. **Usa saltos de línea** entre cada bloque temático para facilitar la lectura (ver ejemplo abajo)

## Formato de salida

Muestra el mensaje final con saltos de línea entre párrafos, claramente delimitado:

---
**Mensaje listo para copiar:**

Hola [Nombre], buenas tardes y gracias por aceptarme como contacto.

[Reconocimiento del recruiter]

[Presentación + Diferencial]

[Contexto opcional]

[Apertura]

Gracias por tu tiempo!
---

## Ejemplo de mensaje generado

Para un recruiter de consultora Manpower:

> Hola Mariano, buenas tardes y gracias por aceptarme como contacto.
>
> Veo que tenés un muy buen recorrido en reclutamiento trabajando con distintos clientes e industrias en Manpower Argentina, por lo que me pareció interesante poder conectar.
>
> Actualmente estoy explorando oportunidades en Supply Chain / Operaciones, principalmente en entornos industriales, con apertura a otros sectores donde pueda aportar una mirada orientada a datos. En los últimos años lideré operaciones de warehouse e inventarios, desarrollando un perfil híbrido que combina gestión operativa y análisis de datos para optimizar eficiencia, inventarios y costos.
>
> Estuve revisando la página de Manpower y por ahora no encontré posiciones para Rosario (donde resido), pero igualmente quería presentarme por si en algún momento surge alguna oportunidad donde mi perfil pueda sumar.
>
> Gracias por tu tiempo!

---

# GUARDADO DEL MENSAJE

## Ubicación

Guarda el mensaje en: `Networking/hr-outputs/`

## Nombre del archivo

Usa el formato: `[nombre]-[apellido]-message.md`

Normaliza el nombre de archivo en minúsculas y reemplaza espacios por guiones.

Ejemplo: `mariano-gomez-message.md` o `micaela-perez-message.md`

## Formato Markdown

El archivo debe tener este formato:

```markdown
# Mensaje de Networking - [Nombre del Recruiter]

**Fecha:** [DD/MM/AAAA]

---

## Datos del Recruiter

- **Nombre:** [Nombre]
- **Apellido:** [Apellido]
- **Tipo:** [Recruiter interno / Consultora / Consultor independiente]
- **Empresa:** [Empresa]

---

## Mensaje

[Mensaje completo con saltos de línea]

---

## Notas

[Contexto adicional usado, si aplica]

---

*Generado con skill-hr-networking*
```

---

# NOTAS

- El mensaje debe ser natural, no robotizado
- Evitar frases cliché o que suenen a plantilla genérica
- Mantener tono cordial pero profesional
- Priorizar la claridad y simplicidad
- **Usar siempre saltos de línea entre párrafos** para facilitar la lectura en LinkedIn
- **Siempre guardar el mensaje** en la carpeta `Networking/hr-outputs/` en formato markdown
