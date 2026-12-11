# Configuración de Don Manuel

1. En Netlify importar este repositorio, rama main. No requiere comando de compilación.
2. En Google Cloud crear un proyecto, habilitar Google Sheets API y crear una cuenta de servicio con clave JSON. Compartir únicamente las dos hojas con el correo de la cuenta de servicio como lector.
3. En Netlify, Project configuration > Environment variables, configurar GOOGLE_CLIENT_EMAIL, GOOGLE_PRIVATE_KEY (valor private_key del JSON), PURCHASES_SHEET_ID, SALES_SHEET_ID y DATA_YEAR (2026). Mantener los secretos exclusivamente en variables de servidor, nunca en GitHub ni en el navegador. No compartir el JSON por chat.
4. Volver a desplegar. Abrir la URL de Netlify, seleccionar el mes; la carga es automática. La página consulta cada 60 segundos mientras esté visible.
5. Verificar totales contra las hojas originales, ausencia de registros, duplicados y acceso sin contraseña (público). La diferencia de ingresos y compras no es utilidad neta. La versión inicial solo admite el año configurado y pestañas de ventas con formato día-mes.

No publicar las hojas de cálculo. El alojamiento está sujeto a las cuotas gratuitas de Netlify y Google.

Advertencia: el dashboard y su API son públicos por decisión del propietario; los totales financieros son accesibles sin autenticación.
