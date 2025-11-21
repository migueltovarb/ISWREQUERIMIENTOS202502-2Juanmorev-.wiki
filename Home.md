# MediSchedule - Sistema de Gestión de Citas Médicas

## Tabla de Contenidos

### 1. [Introducción](1-introduccion.md)
- 1.1 Propósito del Sistema
- 1.2 Cómo leer este documento
- 1.3 Para Quién Es Este Proyecto
- 1.4 El Gran Objetivo
- 1.5 Nuestras Herramientas

### 2. [Descripción General](2-descripcion-general.md)
- 2.1 De Qué Se Trata Este Proyecto
- 2.2 Funciones Principales
- 2.3 Usuarios del Sistema
- 2.4 Funcionamiento Técnico
- 2.5 Tecnologías Permitidas/No Permitidas
- 2.6 Entregables
- 2.7 Supuestos

### 3. [Requisitos del Sistema](3-requisitos-sistema.md)
- 3.1 Interfaz de Usuario
- 3.2 Requisitos Técnicos
- 3.3 Software a Utilizar
- 3.4 Comunicación del Sistema
- 3.5 Flujo de Trabajo

### 4. [Requisitos Funcionales](4-requisitos-funcionales.md)
- 4.1 Módulo de Autenticación
- 4.2 Módulo de Gestión de Citas Médicas
- 4.3 Módulo Médico
- 4.4 Módulo Administrativo

### 5. [Requisitos No Funcionales](5-requisitos-no-funcionales.md)
- 5.1 Objetivos de Negocio
- 5.2 Restricciones de Negocio
- 5.3 Restricciones de Tecnología
- 5.4 Requisitos de Arquitectura
- 5.5 Escenarios de Calidad

---

## Resumen Ejecutivo

**MediSchedule** es una plataforma web innovadora diseñada para revolucionar la gestión de citas médicas. Nuestro objetivo es eliminar las largas esperas telefónicas y los errores de comunicación mediante un sistema intuitivo y eficiente.

### Objetivos Principales
- **Para Pacientes**: Agendar citas 24/7 desde cualquier dispositivo
- **Para Médicos**: Control total sobre agendas y horarios
- **Para Clínicas**: Optimización de recursos y reducción de carga administrativa

### Roles de Usuario
1. **Pacientes**: Registro, búsqueda de médicos, agendamiento y cancelación de citas
2. **Médicos**: Gestión de agenda, visualización de citas, actualización de estados
3. **Administradores**: Gestión completa del sistema, reportes y configuración

---

## Stack Tecnológico

| Capa | Tecnología |
|------|------------|
| Backend | Python + Django 4.2.7 |
| Frontend | HTML5 + CSS3 (Bootstrap 5) |
| Base de Datos | SQLite |
| Autenticación | Sistema de sesiones Django |
| Despliegue | Servidor de desarrollo Django |

---

## Estado del Proyecto

### Completado
- [x] Especificación de requisitos funcionales
- [x] Definición de requisitos no funcionales
- [x] Arquitectura del sistema
- [x] Escenarios de calidad

### En Progreso
- [ ] Desarrollo del backend
- [ ] Diseño de interfaces
- [ ] Implementación de módulos principales

### Pendiente
- [ ] Pruebas de integración
- [ ] Documentación técnica
- [ ] Manual de usuario

---

## Módulos Principales

### Autenticación y Seguridad
- Registro diferenciado (Pacientes/Médicos)
- Sistema de recuperación de contraseñas
- Control de acceso por perfiles
- Sesiones seguras con timeout automático

### Gestión de Citas
- Búsqueda de horarios disponibles en tiempo real
- Agendamiento y cancelación intuitiva
- Sistema de recordatorios automáticos
- Historial completo de citas

### Panel Médico
- Visualización de agenda personalizada
- Gestión de disponibilidad horaria
- Consulta de historial básico de pacientes
- Actualización de estados de cita

### Panel Administrativo
- CRUD completo de médicos y especialidades
- Configuración de horarios laborales
- Generación de reportes estadísticos
- Gestión de días feriados

---

## Métricas de Calidad

| Categoría | Objetivo |
|-----------|----------|
| Rendimiento | < 3 segundos por acción |
| Disponibilidad | 95% del tiempo operativo |
| Usabilidad | Aprendizaje < 30 minutos |
| Concurrencia | 100 usuarios simultáneos |
| Seguridad | 100% contraseñas encriptadas |

---

## Contacto y Soporte

**Equipo de Desarrollo MediSchedule**
- Autor: Juan Diego Moreno Revelo
- Institución: Universidad [cooperativa]
- Tutores: [Miguel Tovar]

