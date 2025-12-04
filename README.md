# Sistema de Reconocimiento Facial

Aplicación web de reconocimiento facial en tiempo real que funciona completamente en el navegador.

## 📋 Requisitos Previos

Antes de usar la aplicación, necesitas descargar los modelos de inteligencia artificial.

### Paso 1: Crear la carpeta `models`

Dentro de la carpeta `reconocimiento-facial`, crea una carpeta llamada `models` (todo en minúscula).

```
reconocimiento-facial/
├── index.html
└── models/          ← Crea esta carpeta
```

### Paso 2: Descargar los modelos

1. Ve a este enlace de GitHub:
   - **https://github.com/justadudewhohacks/face-api.js-models**

2. Descarga el archivo ZIP o clona el repositorio

3. Busca la carpeta `models` dentro de los archivos descargados

4. Copia **todos los archivos** de esa carpeta `models` a tu carpeta `models` que creaste

   Los archivos que necesitas incluyen:
   - `ssd_mobilenetv1_model-weights_manifest.json`
   - `ssd_mobilenetv1_model-shard1` (y otros shards si hay)
   - `face_landmark_68_model-weights_manifest.json`
   - `face_landmark_68_model-shard1`
   - `face_recognition_model-weights_manifest.json`
   - `face_recognition_model-shard1` (y otros shards si hay)

### Paso 3: Verificar la estructura

Tu estructura final debe verse así:

```
reconocimiento-facial/
├── index.html
└── models/
    ├── ssd_mobilenetv1_model-weights_manifest.json
    ├── ssd_mobilenetv1_model-shard1
    ├── face_landmark_68_model-weights_manifest.json
    ├── face_landmark_68_model-shard1
    ├── face_recognition_model-weights_manifest.json
    ├── face_recognition_model-shard1
    └── ... (otros archivos de modelos)
```

## 🚀 Uso

1. Abre el archivo `index.html` en tu navegador moderno (Chrome, Firefox, Edge, etc.)

2. Permite el acceso a la cámara cuando se solicite

3. Espera a que los modelos carguen (verás el indicador cambiar a verde)

4. Para registrar un rostro:
   - Haz clic en "Registrar Rostro"
   - Ingresa el nombre cuando se te pida
   - El rostro quedará guardado en la barra lateral

5. El sistema reconocerá automáticamente los rostros registrados

## 🎨 Características

- ✅ Diseño limpio y profesional
- ✅ Carga de modelos desde carpeta local (sin dependencias externas)
- ✅ Reconocimiento en tiempo real
- ✅ Registro de múltiples rostros
- ✅ Estadísticas en tiempo real
- ✅ Interfaz responsiva

## ⚠️ Notas Importantes

- Los modelos deben estar en la carpeta `./models` relativa al archivo HTML
- Se requiere conexión a Internet solo para cargar la librería face-api.js (una vez)
- Los modelos se cargan desde tu computadora (no necesitas internet después)
- Funciona mejor con buena iluminación
- El umbral de reconocimiento es 0.6 (distancia euclidiana)

## 🐛 Solución de Problemas

**Error: No se pueden cargar los modelos**
- Verifica que la carpeta `models` exista y contenga los archivos necesarios
- Asegúrate de que los nombres de los archivos sean correctos
- Abre la consola del navegador (F12) para ver errores detallados

**Error: No se puede acceder a la cámara**
- Verifica los permisos del navegador
- Asegúrate de que ninguna otra aplicación esté usando la cámara
- Intenta recargar la página

**El reconocimiento no funciona bien**
- Asegúrate de tener buena iluminación
- El rostro debe estar bien visible y frontal
- Prueba registrar el rostro nuevamente en diferentes condiciones de luz
