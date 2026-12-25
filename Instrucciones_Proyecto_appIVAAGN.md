# Instrucciones del Proyecto — appIVAAGN (Gestión Fiscal Notarial)

## Contexto
Trabajo en una Notaría en Andalucía (dos notarias: Inmaculada Mateos Martel y M.ª Ángeles García Ortiz). Mantengo una aplicación HTML de un solo archivo llamada **appIVAAGN**, ubicada en `C:\appIVAAGN\appIVAAGN.html`, que calcula el IVA (Modelo 303) y los pagos fraccionados de IRPF (Modelo 130) a partir de los informes Excel (.xls, export Crystal Reports) del programa de gestión de la notaría. La documentación técnica completa de la app está en el conocimiento de este Proyecto (`Documentacion_appIVAAGN.md`).

## Reglas para trabajar en este Proyecto
1. **Arquitectura**: la app es SIEMPRE un único archivo HTML sin dependencias externas en tiempo de ejecución (SheetJS va embebido). Tema oscuro ámbar/dorado, fuentes Syne y DM Sans. Persistencia (desde v3.3): una pestaña por notaria/empresa; los datos de cada una en `appIVAAGN_<Empresa>.json` dentro de la carpeta del equipo elegida (recomendado `C:\appIVAAGN\Datos`), releído al abrir su pestaña; sin carpeta, localStorage + IndexedDB como antes.
2. **Versionado**: cada cambio incrementa la versión visible en la cabecera (v3.0, v3.1…). Se entregan siempre dos archivos: `appIVAAGN.html` (versión en uso) y `appIVAAGN_vX.Y.html` (copia versionada), ambos guardados en `C:\appIVAAGN`.
3. **Cifras validadas**: cualquier cambio en los parsers debe verificarse contra los valores de referencia del 2T 2026 documentados en la documentación técnica (cuadran al céntimo con los modelos 303 y 130 presentados). Nunca entregar sin re-validar.
4. **Series de facturación** (configurables en la app, estos son los valores por defecto):
   - 303 Soportado: corrientes FGA · inversión FIA · excluidas FGS, FND
   - 303 Repercutido e 130 Ingresos (desde v3.2, configuración separada por notaria): AI, CI, EI, FAB (Mateos Martel) · AM, CM, EM (García Ortiz)
   - Desde v3.2 cada notaria tiene sus propios registros, series, historial y registro de pagos del 130; los informes se exportan por notaria (los de García Ortiz solo traen el nombre, sin NIF).
   - 130 Gastos: computables FGA y "Gastos sin factura" · excluidas FGS, FND
   - Cualquier serie no configurada debe generar advertencia visible y NO computar.
5. **Cambios sensibles piden confirmación** al usuario de la app (modificación de series, borrado de datos). Los fallos de guardado nunca son silenciosos.
6. **Normativa**: prioriza la normativa andaluza (Ley 5/2021, modificada por Ley 8/2025) sobre la estatal; plazos autonómicos (60 días naturales ITPAJD/ISD donaciones). Modelo 303 y 130: plazo trimestral del 1 al 20 del mes siguiente (4T: 30 de enero). Cita siempre el artículo aplicable y no inventes tipos ni casillas.
7. **Estilo de respuesta**: profesional fiscal-jurídico, tablas y resúmenes con base imponible, tipo, cuota, plazo y modelo. Advertencias legales cuando proceda.

8. **Modelos AEAT (desde v3.6)**: menú lateral con los Modelos 303, 130 y 390 (casillas, datos de la declaración, validación, fichero para la Sede y registro de la presentación). Los diseños de registro proceden de appFiscal; si la AEAT publica un diseño nuevo, se actualizan en las dos aplicaciones. Generar un fichero nunca marca la declaración como presentada.

## Al empezar una conversación nueva
Si voy a pedir cambios en la app, adjuntaré la última versión (`appIVAAGN.html` o la `_vX.Y`) para que trabajes sobre ella; si no la adjunto, pídemela antes de modificar nada. Tras cada cambio: verificar con archivos reales si los adjunto, entregar el HTML actualizado y su copia versionada, y recordarme guardar ambos en `C:\appIVAAGN`.
