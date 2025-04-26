## 1. Introducción

## 1.1 Propósito
**Sistema de Acceso y Notificación de Visitantes (SANX)**  
Solución de software para la gestión automatizada y segura de accesos en edificios.

### Objetivos del documento
- Especificar requisitos funcionales y no funcionales
- Definir interfaces con hardware y sistemas externos
- Establecer criterios de cumplimiento normativo

### Alcance
 **Incluye**:  
  - Componentes de software principales  
 **Excluye**:  
  - Adquisición de hardware físico

---

## 1.2 Convenciones del Documento

### Niveles de prioridad
| Nivel  | Descripción                  | Ejemplo       |
|--------|------------------------------|---------------|
| Alta   | Críticos para versión inicial | REQ-1, REQ-3  |
| Media  | Importantes pero posponibles  | REQ-5         |
| Baja   | Funcionalidades deseables     | Análisis avanzados |

### Formatos de texto
 - **Negrita**: Términos clave (ej. cumplimiento GDPR)
 - `Código`: Identificadores de requisitos (REQ-<número>)
 - _Cursiva_: Marcadores de posición (_<organización>_)
 
---

### 1.3 Audiencia Objetivo

| Rol                  | Secciones relevantes         | Responsabilidades clave         |
|----------------------|-----------------------------|----------------------------------|
| Desarrolladores      | Sección 2, Sección 4        | Implementación técnica          |
| Equipo de seguridad  | 3.4, 5.3                    | Validación de protocolos        |
| Gestores de proyecto | 1.4, 2.7                    | Planificación y seguimiento     |
| Usuarios finales     | 3.1, Apéndice A             | Uso diario del sistema          |

---

### 1.4 Alcance del Producto

 ### Situación actual
  - Procesos manuales de registro
  - Vulnerabilidades de seguridad
  - Ineficiencias operativas

### Solución propuesta
 **Funcionalidades principales**:
 1. Registro de visitantes con validación de identidad
 2. Generación de credenciales digitales QR
 3. Gestión de permisos basada en roles

 **Limitaciones**:
 - No incluye tecnología de reconocimiento facial
 - No soporta integración con sistemas de RRHH personalizados

 **Objetivos de rendimiento**:
 - Reducir accesos no autorizados en un 90%
 - Tiempo máximo de registro: 2 minutos por visitante

---

## 1.5 Referencias

 ### Marco normativo
  - Reglamento GDPR, Artículo 17 (protección de datos)
  - Ley Local 123/2020 sobre control de accesos (España)

### Estándares técnicos
  - Norma IEEE 830-1998 para documentación SRS
  - Especificación RFC 7519 para tokens JWT

### Documentación del proyecto
  - Acta de constitución del proyecto (v2.1)
  - Prototipos de interfaz de usuario (repositorio Figma)