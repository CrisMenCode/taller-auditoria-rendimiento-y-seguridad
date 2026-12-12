# Auditoría de rendimiento y seguridad de una aplicación web

**Aprendiz:** Cristian Felipe Meneses Jimenez  
**Programa:** Tecnología en Análisis y Desarrollo de Software, SENA – CTPI  
**RAP:** Pruebas Unitarias  
**Instructor:** Ing. Jeferson Andres Muñoz  
**Fecha de entrega:** 11 de diciembre de 2026

## Secuencia del taller

1. **Selección y reconocimiento de la aplicación.** Se identificó Avisens, una plataforma web para el seguimiento de lotes avícolas. El escaneo se realizó sobre su despliegue en Vercel y la prueba de carga se ejecutó en un servidor Python de laboratorio en `127.0.0.1:8000`. El alcance de cada entorno se describe en el [informe técnico](documento/informe-tecnico.pdf).
2. **Prueba de carga con Vegeta (opción B).** Se enviaron solicitudes GET a la ruta raíz del servidor local a una tasa objetivo de 10 solicitudes por segundo durante 5 segundos. La ejecución original obtuvo 50 respuestas HTTP 200, 0 % de error y un percentil 95 de 2,210 ms. Véanse el [reporte JSON original](evidencias/carga/vegeta-results.json) y la [gráfica de latencias](evidencias/carga/latencias-vegeta.png).
3. **Prueba de seguridad con HostedScan (opción A).** El escaneo ZAP Passive de Avisens registró tres alertas de severidad media: ausencia de CSP, falta de integridad de subrecursos y una configuración permisiva de CORS. Véanse el [resumen de HostedScan](evidencias/seguridad/hostedscan-resultados.png) y el [detalle de CORS](evidencias/seguridad/hostedscan-detalle-cors.png).
4. **Análisis comparativo.** El informe responde las cuatro preguntas de la fase 4, presenta las conclusiones y prioriza las recomendaciones a partir de las dos pruebas.

## Documento de entrega

- [Informe técnico en PDF](documento/informe-tecnico.pdf)
- [Versión editable en Word](documento/informe-tecnico.docx)

## Réplica de la prueba de carga

La réplica del 11 de diciembre de 2026 conservó la configuración original y obtuvo 50 respuestas HTTP 200, 0 % de error y un percentil 95 de 1,940 ms. Los indicadores del informe técnico corresponden a la ejecución original. La réplica se documenta en su propio [reporte de texto](evidencias/carga/replica/reporte.txt) y [reporte JSON](evidencias/carga/replica/vegeta-results.json).
