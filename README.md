## Hi there 👋

<!--
**Mac-Tapia/Mac-Tapia** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

## 🔐 Cómo Generar un Nuevo Token de GitHub

Para trabajar con repositorios y APIs de GitHub, necesitas generar un Personal Access Token (PAT). Aquí están los pasos:

### Pasos para Generar un Token:

1. **Ve a la configuración de tu cuenta:**
   - Haz clic en tu foto de perfil en la esquina superior derecha
   - Selecciona "Settings" (Configuración)

2. **Accede a Developer Settings:**
   - Desplázate hacia abajo en el menú lateral izquierdo
   - Haz clic en "Developer settings"

3. **Crea un nuevo token:**
   - Selecciona "Personal access tokens" → "Tokens (classic)"
   - Haz clic en "Generate new token" → "Generate new token (classic)"

4. **Configura tu token:**
   - Dale un nombre descriptivo (ej: "Jupyter Notebooks Access")
   - Selecciona la fecha de expiración
   - Selecciona los permisos necesarios (scopes):
     - `repo` - Para acceso completo a repositorios privados
     - `workflow` - Para trabajar con GitHub Actions
     - `read:org` - Para leer información de la organización

5. **Genera y copia el token:**
   - Haz clic en "Generate token"
   - **¡IMPORTANTE!** Copia el token inmediatamente - no podrás verlo de nuevo

### 💡 Uso del Token:

```bash
# Clonar un repositorio usando token
git clone https://[TOKEN]@github.com/username/repository.git

# Configurar token en Git
git config --global credential.helper store
git pull  # Ingresa el token cuando se solicite
```

### ⚠️ Seguridad:
- Nunca compartas tu token públicamente
- No lo subas a repositorios
- Usa tokens con los permisos mínimos necesarios
- Considera usar tokens con fecha de expiración
