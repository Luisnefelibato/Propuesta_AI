# 🚀 INSTRUCCIONES PARA SUBIR A GITHUB

## Paso 1: Crear Repositorio en GitHub

1. Ve a [github.com](https://github.com)
2. Haz clic en el botón **"New"** (o **"+"** → **"New repository"**)
3. Configura el repositorio:
   - **Repository name**: `propuesta-tecnica-ia` (o el nombre que prefieras)
   - **Description**: "Landing page profesional para propuesta técnica de Asistente Virtual con IA"
   - **Visibility**: Público o Privado (según prefieras)
   - **NO** marques "Initialize with README" (ya tenemos uno)
4. Haz clic en **"Create repository"**

---

## Paso 2: Subir los Archivos

### Opción A: Usando Git Command Line

```bash
# 1. Inicializar repositorio local
git init

# 2. Agregar todos los archivos
git add .

# 3. Hacer commit inicial
git commit -m "Initial commit - Propuesta Técnica Asistente Virtual IA"

# 4. Renombrar rama a main
git branch -M main

# 5. Conectar con GitHub (reemplaza TU_USUARIO y TU_REPO)
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git

# 6. Subir archivos
git push -u origin main
```

### Opción B: Usando GitHub Desktop

1. Abre **GitHub Desktop**
2. Ve a **File** → **Add Local Repository**
3. Selecciona la carpeta del proyecto
4. Haz clic en **"Publish repository"**
5. Selecciona el nombre y visibilidad
6. Haz clic en **"Publish Repository"**

### Opción C: Arrastrar y Soltar (Más Simple)

1. En tu repositorio de GitHub, ve a **"uploading an existing file"**
2. Arrastra TODOS los archivos del proyecto
3. Escribe un mensaje: "Propuesta técnica completa"
4. Haz clic en **"Commit changes"**

---

## Paso 3: Activar GitHub Pages

1. En tu repositorio, ve a **Settings**
2. En el menú lateral, busca **Pages**
3. En **Source**, selecciona:
   - Branch: **main**
   - Folder: **/ (root)**
4. Haz clic en **Save**
5. Espera 1-2 minutos

---

## Paso 4: Obtener tu URL

Tu sitio estará disponible en:
```
https://TU_USUARIO.github.io/NOMBRE_DEL_REPO/
```

Por ejemplo:
```
https://luisfernando.github.io/propuesta-tecnica-ia/
```

GitHub te mostrará la URL exacta en la sección de **Pages**.

---

## 🎯 Archivos que se Subirán

```
propuesta-tecnica/
├── index.html              ✅ Página principal
├── css/
│   └── style.css          ✅ Estilos
├── js/
│   └── main.js            ✅ JavaScript
├── README.md              ✅ Documentación
├── PRECIOS.md             ✅ Estructura de precios
├── DEPLOY.md              ✅ Este archivo
└── .gitignore             ✅ Archivos a ignorar
```

**NO se subirán** (por el .gitignore):
- Carpeta `docs/` con los archivos .docx
- Archivos temporales

---

## ✅ Verificación

Después de desplegar, verifica:

1. ✅ La página carga correctamente
2. ✅ El logo se ve bien
3. ✅ Todas las secciones funcionan
4. ✅ El botón de WhatsApp funciona (+57 319-343-1250)
5. ✅ La página es responsive (prueba en móvil)
6. ✅ Todas las animaciones funcionan

---

## 🔧 Actualizaciones Futuras

Cuando quieras hacer cambios:

```bash
# 1. Hacer cambios en los archivos

# 2. Agregar cambios
git add .

# 3. Commit
git commit -m "Descripción de los cambios"

# 4. Subir
git push
```

Los cambios se verán en tu sitio en 1-2 minutos.

---

## 📱 Compartir tu Propuesta

Una vez desplegado, comparte:

```
🚀 Propuesta Técnica - Asistente Virtual con IA

Revisa nuestra propuesta completa aquí:
https://TU_USUARIO.github.io/NOMBRE_DEL_REPO/

• Dos opciones tecnológicas (n8n y Latenode)
• Roadmap de escalabilidad completo
• Precios transparentes en COP
• Timeline de 2 semanas

¿Tienes dudas? Contáctame:
📱 WhatsApp: +57 319-343-1250
```

---

## 🆘 Problemas Comunes

### El sitio no carga
- Espera 2-5 minutos después de activar GitHub Pages
- Verifica que el repositorio sea público
- Asegúrate de que el archivo se llame `index.html` (minúsculas)

### Las imágenes no cargan
- Verifica que las URLs sean correctas
- El logo usa una URL externa, debe funcionar siempre

### El botón de WhatsApp no funciona
- Verifica el formato: `https://wa.me/573193431250`
- No uses espacios ni guiones en el número

---

## 💡 Dominio Personalizado (Opcional)

Si quieres usar tu propio dominio (ej: propuesta.tudominio.com):

1. Compra un dominio
2. En GitHub Pages settings, agrega tu dominio custom
3. Configura los DNS según las instrucciones de GitHub
4. Espera 24-48 horas para propagación

---

**¡Listo! Tu propuesta está online y lista para impresionar a tus clientes 🎉**