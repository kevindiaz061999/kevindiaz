# App Rural — Plan de estructura (v0.1)

App para estudiantes/profesionales en su **año rural** de **Medicina, Enfermería y Odontología**.
Mismo patrón técnico que *granja-conejos-diaz*: **PWA en Netlify + Supabase**, funciona sin internet y sincroniza cuando hay señal.

---

## 1. Principios

1. **Offline primero.** En el subcentro casi nunca hay señal: todo se guarda primero en el dispositivo (IndexedDB) y se sincroniza con Supabase cuando vuelve el internet. Nada se pierde.
2. **Una app, tres carreras.** Al registrarse el usuario elige su carrera; el menú muestra las herramientas comunes + las de su carrera.
3. **Datos de pacientes protegidos.** Cada estudiante ve solo SUS pacientes (Row Level Security). Datos de salud = datos sensibles (LOPDP Ecuador): cifrado, mínimo necesario, consentimiento.
4. **Instalable en el celular** (PWA, "Agregar a pantalla de inicio") con notificaciones push.

---

## 2. Módulos

### A. Núcleo (todas las carreras)
| Módulo | Qué hace |
|---|---|
| Registro / login | Cuenta con correo; perfil: carrera, unidad de salud, provincia, cohorte (ej. sept 2026–ago 2027) |
| **Mis pacientes** | Ficha básica: nombres, cédula, fecha nac., sexo, comunidad, teléfono, grupo prioritario (embarazada, niño <5, adulto mayor, crónico, discapacidad) |
| **Agenda de seguimiento** | Citas y controles por paciente, vista día/semana/mes, estados: pendiente · cumplido · no asistió |
| **Alertas** | Push + bandeja: paciente que no llegó a su vacuna/control, controles próximos (3 días antes), embarazadas sin control >30 días, crónicos sin control |
| Visitas domiciliarias / extramural | Registro de visita con ubicación GPS de la vivienda |
| Mi rural | Fechas clave: inicio, informe final, vacaciones, contactos del distrito |
| Biblioteca | Contenido del año rural por módulos (protocolos MSP, guías) |
| Respaldo | Exportar a Excel/PDF mis pacientes y mi producción |

### B. Herramientas MEDICINA
- Buscador CIE-10
- Vademécum (buscador de fármacos)
- Calculadora de dosis pediátricas
- AIEPI: plan de rehidratación A/B/C
- Control niño sano (curvas OMS peso/talla/IMC, hitos del desarrollo)
- Control prenatal (FUM → FPP, semanas, controles y exámenes por trimestre, riesgo obstétrico)
- Dispensarización + riesgo familiar (ficha familiar)
- Generador de recetas y formularios (008, 053, 024…)
- Plantillas médicas (notas SOAP, certificados)
- Detector analítico PRAS (revisión de registros antes de subir)

### C. Herramientas ENFERMERÍA
- **Esquema de vacunación (PAI)** por edad con próximas dosis calculadas automáticamente → genera las alertas de inasistencia
- Tarjetero / seguimiento de vacunación por paciente
- Calculadora de goteo y dilución de medicamentos
- Signos vitales por edad (rangos normales)
- Control de cadena de frío (registro de temperatura 2 veces/día con alerta fuera de rango)
- Tamizaje neonatal / curvas de crecimiento
- Plantillas de notas de enfermería (SOAPIE)

### D. Herramientas ODONTOLOGÍA
- **Odontograma** digital por paciente
- Índices: CPOD / ceod, IHOS (higiene oral)
- Dosis de anestésicos locales (máx. cartuchos por peso)
- Profilaxis antibiótica y analgesia odontológica
- Calendario de erupción dentaria
- Programa de fluorización / sellantes escolares (seguimiento por escuela)
- Plantillas: consentimiento, historia clínica odontológica

### E. Panel docente (para ti)
- Ver a tus estudiantes, su producción (pacientes, controles, vacunas) y alertas pendientes — **sin** ver datos identificables del paciente si no hace falta
- Publicar contenido/avisos a todos o por carrera

---

## 3. Arquitectura

```
Celular (PWA)                         Nube
┌──────────────────────────┐          ┌──────────────────────────┐
│ UI (HTML/JS)             │          │ Netlify (hosting + func.)│
│ IndexedDB (todo local)   │◄──sync──►│ Supabase Postgres + RLS  │
│ Cola de cambios offline  │          │ Supabase Auth            │
│ Service Worker (caché)   │◄──push───│ Función programada diaria│
└──────────────────────────┘          │ que calcula alertas      │
                                      └──────────────────────────┘
```

- **Sincronización:** cada registro tiene `id` (UUID generado en el celular), `updated_at` y `deleted` (borrado lógico). Al reconectar: se suben los cambios pendientes y se bajan los cambios de otros dispositivos; gana el más reciente.
- **Alertas:** una función programada en Netlify corre cada mañana, busca citas/vacunas vencidas no cumplidas y envía push (tabla `suscripciones`, igual que en la granja). En el celular también se calculan localmente para que funcionen sin internet.
- **Datos de referencia** (CIE-10, vademécum, esquema PAI, curvas OMS) se descargan una vez y quedan en el celular.

## 4. Base de datos (Supabase, proyecto nuevo)

| Tabla | Campos clave |
|---|---|
| `perfiles` | user_id, nombre, carrera (medicina/enfermeria/odontologia), rol (estudiante/docente), unidad_salud, cohorte |
| `pacientes` | id, user_id, nombres, cedula, fecha_nac, sexo, comunidad, telefono, grupos_prioritarios[], lat/lng |
| `citas` | id, paciente_id, tipo (control_prenatal, niño_sano, vacuna, crónico, odonto…), fecha, estado, notas |
| `vacunas` | id, paciente_id, vacuna, dosis, fecha_programada, fecha_aplicada, lote |
| `atenciones` | id, paciente_id, fecha, motivo, cie10[], soap (json) |
| `controles_prenatales` | id, paciente_id, fum, fpp, sg, peso, ta, au, fcf, riesgo |
| `controles_nino` | id, paciente_id, peso, talla, pc, hitos (json) |
| `odontogramas` | id, paciente_id, piezas (json), cpod, ihos |
| `familias` | id, ficha familiar, riesgo, miembros |
| `alertas` | id, user_id, paciente_id, tipo, fecha, leida |
| `suscripciones` | push del dispositivo |
| `contenido` | módulos de biblioteca (por carrera) |

Todas con RLS: `user_id = auth.uid()`; el docente lee solo resúmenes.

## 5. Fases de desarrollo

| Fase | Entregable | Resultado |
|---|---|---|
| **1. Base** | Proyecto Netlify + Supabase, login, perfil con carrera, PWA instalable, motor offline + sync | La app abre sin internet y guarda |
| **2. Pacientes + agenda** | Fichas, citas, estados, vista calendario | Ya sirve en el día a día |
| **3. Alertas** | Vacunación PAI, inasistencias, push diario | El "aviso cuando no llega a su vacuna" |
| **4. Herramientas Medicina** | CIE-10, dosis, AIEPI, prenatal, niño sano, recetas | |
| **5. Herramientas Enfermería** | Goteo, signos vitales, cadena de frío | |
| **6. Herramientas Odontología** | Odontograma, CPOD/IHOS, anestésicos | |
| **7. Panel docente + biblioteca** | Seguimiento de estudiantes, contenido por módulos | |
| **8. Exportes** | Excel/PDF de producción y pacientes | |

## 6. Pendiente de definir

- ¿Qué es exactamente el **"sistema PELDI"**? (¿se refiere a otro sistema / programa del MSP?)
- Nombre de la app y dominio
- ¿App gratuita para tus estudiantes o con suscripción / código de acceso?
- ¿Tú (docente) debes ver los pacientes de cada estudiante o solo sus cifras?
- Contenido: ¿ya tienes los módulos del año rural (PDF/videos) para cargarlos?
- Supabase gratis permite 2 proyectos activos: hoy está *granja-conejos* activo y uno pausado → se puede reutilizar/eliminar el pausado o pasar a plan Pro.
