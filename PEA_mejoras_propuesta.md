# Propuesta Funcional: PEA 2024 – Mejoras en HAFYCO e Instalaciones en Obra

Este documento transforma el conjunto de consultas y entendimientos previos en una propuesta funcional operativa para el desarrollo e implementación de mejoras en HAFYCO, Portales (Empresas, Profesionales, Instalaciones) y App móvil. Incluye alcance, requerimientos detallados, reglas de negocio, notificaciones, auditoría, integraciones, criterios de aceptación y definiciones pendientes.

## 1. Alcance y Objetivos
- Objetivo: Implementar mejoras funcionales y de gestión de estados, permisos y reportes en HAFYCO y portales relacionados, agregando automatismos de notificación y soporte a instalaciones en obra, sin afectar circuitos externos ya confirmados.
- Sistemas impactados: HAFYCO (Backoffice), Portal Empresas Elevadores (ECA), Portal Profesionales, Portal Instalaciones (IFCI, RAT, ELE), App móvil.
- Integraciones: SADE (certificados), DGFYCO (notificaciones mail), LIZA (visualización/registro de informes – a definir), ABM Consejos (inhibición/bloqueo – definido).

## 2. Glosario
- ECA: Empresas conservadoras de Ascensores (Elevadores).
- IFCI: Instalaciones Fijas Contra Incendio.
- RAT: Revisión de Artefactos Térmicos (calderas, etc.).
- SADE: Sistema de Gestión Documental para certificados.
- DGFYCO: Autoridad de control receptora de avisos e inspecciones.

## 3. Principios y Supuestos Confirmados
- Tipo de contribuyente es obligatorio para Empresas Mantenedoras de Elevadores.
- No existen subestados; sólo estados definidos.
- “Baja de permiso” ≡ “Baja de empresa” a efectos operativos (único mecanismo).
- Periodicidad de permisos: máximo 12 meses corridos.
- Eliminación de “Plantel técnico” y “Responsables” no afecta otros circuitos.
- Registro en base de datos del mail enviado por baja de permiso, con fecha/hora y detalle.
- Descarga del certificado SADE disponible en portal ECA.

## 4. Cambios de Datos y Modelo
- Empresas Mantenedoras (ECA):
  - Nuevo campo obligatorio: “Tipo de contribuyente” [Monotributista | Persona Jurídica | Autónomo].
  - Sección “Datos del organismo” pasa a “Datos de permiso”.
  - Campos de sólo lectura: “Último usuario que modificó el permiso”, “Fecha/hora última modificación”.
  - Nueva sección “Estado del permiso” con acciones: cambiar estado, subir/descargar certificado SADE, ver historial, observaciones, agregar período de permiso, ver historial de períodos.
  - Eliminación de inputs de “Plantel técnico” y “Responsables”.
- Trazabilidad de mails:
  - Persistir eventos de envío por “Baja de permiso” con: fecha/hora, destinatarios, asunto, cuerpo/plantilla aplicada, resultado de envío, detalle del motivo: “Rechazado por baja de permiso conservador”.
- Instalaciones asociadas a Obra:
  - Flag/propiedad en IFCI (y contexto de búsqueda/listados) “Pertenece a obra (En ejecución)”.
  - Capacidad de marcar visualmente en listados/tablas y exportar a Excel.

## 5. Gestión de Estados y Períodos (Empresas ECA)
- Estados empresa: [Vigente, Vencido, Rechazado por baja de permiso conservador, Inhibida/Bloqueada por consejo, Fuera de servicio por autoridad de control – si aplica].
- Transiciones permitidas: a definir en diagrama, con reglas por evento (ver Pendientes). Por ahora:
  - Alta/renovación de permiso → Vigente (requiere certificado SADE válido y período definido).
  - Vencimiento automático → Vencido (según fecha fin del último período activo).
  - Baja de permiso → Rechazado por baja de permiso conservador (dispara notificación y registro).
  - Inhibición/Bloqueo representante técnico (desde Consejos) → Impacto en estado visible en HAFYCO (confirmado). Definir si impacta instalaciones o sólo empresa.
- Períodos de permiso:
  - Agregar período: rango de fechas con duración ≤ 12 meses. No superpuestos; sólo se puede eliminar el último registro (confirmar eliminación de columna “Dada de baja”).
  - Validaciones: fechas consistentes, no solapadas, certificado SADE adjunto cuando aplique.

## 6. Automatismos y Notificaciones
- Eventos que disparan correo automático:
  - Baja de permiso: mail a empresa; registrar en BD fecha/hora, resultado, detalle “Rechazado por baja de permiso conservador”.
  - Inhibición/Bloqueo representante técnico: mail a empresa mantenedora (y a definir si a ciudadano asociado). Origen del evento: ABM Consejos.
  - Libro vencido en patentes ECA: notificación a empresa y ciudadano.
- Plantillas de correo: a definir por cada evento con variables disponibles (empresa, CUIT, instalación/patente, estado previo/nuevo, fechas, enlace a portal, datos de contacto).
- Destinatarios DGFYCO en inspecciones: definir casilla(s) o asignación dinámica.

## 7. Buscadores, Listados y Exportaciones
- HAFYCO – Instalaciones ECA/IFCI:
  - Filtro adicional: “Pertenece a obra (Sí/No)”.
  - Columna/indicador visual en resultados: “En obra” (ícono/resaltado). Diseño UX a confirmar.
  - Exportar Excel: incluir columna “Pertenece a obra” (Sí/No).
- Empresas:
  - Exportar Excel del listado: agregar “Estado” y “Tipo de contribuyente”.
- Portal ECA:
  - Botón “Descargar certificado SADE (último)”. Definir si reemplaza o se versiona historial (ver Pendientes).

## 8. IFCI en Obra (Portal Instalaciones + Backoffice)
- Nueva relación Ciudadano-Ubicación: “Director de Obra”.
- Al ingresar como Director de Obra, el portal muestra sólo IFCI y un campo para marcar “Obra en ejecución”.
- Al finalizar obra:
  - Las instalaciones pasan a trámite en backoffice para reasignación al Administrador de la ubicación.
  - Definir si el traspaso es automático o manual, y notificaciones asociadas.
- Toma por otro Director Técnico: definir proceso (condiciones, aprobación, auditoría, notificaciones).

## 9. Portal de Profesionales – Informes en Obra
- Nuevo “informe inicial” y “informe periódico” para instalaciones en obra.
- Contenido mínimo a definir: datos de obra, instalación, hitos, responsables, checklists específicos, evidencias adjuntas.
- Periodicidad del informe periódico: a definir (mensual/trimestral/por hito).
- Campo “concepto”/estado del informe: opciones “Instalación en ejecución” y “Obra finalizada”. Definir si es informativo o cambia reglas/validaciones.

## 10. Formularios de Informes Iniciales (IFCI y RAT)
- Ajustes en Web y App móvil (paridad funcional):
  - Ratificar si cambios son idénticos entre Web/App o si difieren.
  - Si difieren, especificar campos y reglas por plataforma.
- Checklist específico por tipo de instalación (RAT: modificaciones importantes): definir campos, validaciones, adjuntos y reglas de visibilidad.

## 11. Inspección anual de Calderas y Prueba Hidráulica
- Portal de Profesionales:
  - Solicitar turno eligiendo día/hora disponibles (fuente de agenda a definir: agenda DGFYCO/calendario interno).
  - Enviar correo a DGFYCO con datos de la solicitud.
- Resultado de inspección y certificado: visibles en HAFYCO; posibilidad de “enviar” a profesional/usuario o disponibilidad en portales (definir caso de uso).
- Nuevo estado: “Fuera de servicio por autoridad de control” para RAT, ELE e IFCI.
- Control de vencimientos: definir mecanismo (jobs, recordatorios, dashboard, notificaciones).
- LIZA: definir cómo se genera/registra/consulta el “Informe en LIZA” y su trazabilidad.

## 12. Seguridad, Roles y Auditoría
- Rol especial para dar de baja empresa (permiso explícito y auditado).
- Auditoría de acciones clave: cambios de estado, períodos, subida/descarga de certificados, cambios de expediente, toma/reasignación de instalaciones en obra, envíos de mails.
- Registro mínimo de auditoría: usuario, fecha/hora, acción, entidad, valores previos/nuevos, referencia a archivos.

## 13. UX y Accesibilidad
- Indicadores claros de “En obra” en listados (ícono/resaltado, tooltip).
- Formularios con validaciones inline y mensajes de error consistentes.
- Descargas visibles y accesibles (certificado SADE último o versión seleccionada).

## 14. Criterios de Aceptación (por bloque)
- Notificaciones automáticas:
  - Al bajar permiso, se registra y envía mail con plantilla aprobada, persistiendo fecha/hora, resultado y detalle. Pruebas con casos OK y fallidos.
  - Inhibición/bloqueo desde Consejos dispara mail a empresa; estado visible en HAFYCO se actualiza.
  - Libro vencido ECA dispara notificación a empresa y ciudadano.
- Estado del permiso y períodos:
  - No se pueden crear períodos > 12 meses ni con solapamiento.
  - Sólo se elimina el último período. Historial visible.
  - Cambio de estado respeta transiciones permitidas y valida prerequisitos.
- Buscadores/exportaciones:
  - Filtro “Pertenece a obra” funciona y la exportación incluye la columna.
  - Listados muestran indicador visual consistente y accesible.
- IFCI en obra:
  - Director de Obra ve sólo IFCI y puede marcar obra en ejecución.
  - Finalizar obra inicia trámite en backoffice con notificación y auditoría.
- Inspecciones RAT/Calderas:
  - Selección de turnos muestra sólo disponibilidad vigente; se notifica a DGFYCO.
  - Estado “Fuera de servicio…” impacta visibilidad y flujos acordados.
- App móvil:
  - Paridad de campos/reglas con Web donde aplique; diferencias documentadas.

## 15. Definiciones Pendientes
- Diagrama de ciclo de vida de Empresas ECA: estados, transiciones y eventos disparadores (incluye inhibición/bloqueo y su impacto en instalaciones).
- Comportamiento exacto de “Agregar período de permiso”: validaciones, prerequisitos, relación con SADE, reglas de edición/eliminación.
- Cambios de estado: restricciones por rol, precondiciones, efectos colaterales.
- “Modificar datos de expediente”: presencia en alta vs. edición y necesidad de histórico (inconsistencia actual).
- Grilla “Fechas de vencimiento”: confirmar eliminación de columna “Dada de baja” y regla “sólo eliminar último”.
- Campo “Resultado” de mails: confirmar uso único vs. estado de envío en página 11 (hay contradicción).
- Descarga de “último permiso”: ¿reemplazo del archivo o versionado? Definir estrategia.
- Portal Profesionales – Informes: campos, periodicidad, y si “concepto” cambia reglas.
- Toma por otro Director Técnico: flujo y aprobaciones.
- Finalización de obra: automático vs. manual; acciones exactas en portales y backoffice.
- Agenda de turnos para inspecciones: fuente, reglas de disponibilidad, reasignaciones y cancelaciones.
- LIZA: responsabilidades de generación/consulta del informe y sincronización.
- Control de vencimientos RAT/hidráulicas: mecanismo técnico, notificaciones y responsables.
- Plantillas de correo: contenidos, destinatarios (incluida casilla DGFYCO), enlaces y variables.

## 16. Plan de Implementación (alto nivel)
- Iteración 1: Modelo y backoffice ECA (tipo contribuyente, estados, períodos, certificaciones SADE, auditoría básica, exportación Excel).
- Iteración 2: Automatismos de notificación y registro de mails (baja permiso, inhibición/bloqueo, libro vencido), plantillas y pruebas.
- Iteración 3: Obra en IFCI (Director de Obra, flag en obra, listados, exportaciones, UX indicadores).
- Iteración 4: Informes Profesionales en obra (inicial/periódico) + ajustes Web/App.
- Iteración 5: Inspecciones calderas/prueba hidráulica (turnos, notificaciones DGFYCO, estado fuera de servicio, certificados y visibilidad en HAFYCO).
- Iteración 6: Auditoría avanzada, seguridad por roles y ajustes de usabilidad.

## 17. Estimación Referencial y Riesgos
- Estimación sujeta al cierre de “Definiciones Pendientes”.
- Riesgos: dependencias externas (SADE/LIZA/Consejos), definición de agendas DGFYCO, ambigüedades de ciclo de vida, diseño de plantillas.

## 18. Aprobaciones y Próximos Pasos
- Validar este documento funcional con las áreas involucradas.
- Resolver “Definiciones Pendientes” con responsables y due dates.
- Congelar alcance de la Iteración 1 para iniciar diseño técnico y desarrollo.

