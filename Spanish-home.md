# Asistente de Voz: Barpsy

## Tabla de Contenidos
- [[Introducción](https://chatgpt.com/?temporary-chat=true#introducci%C3%B3n)](#introducción)
- [[Características](https://chatgpt.com/?temporary-chat=true#caracter%C3%ADsticas)](#características)
- [[Instalación](https://chatgpt.com/?temporary-chat=true#instalaci%C3%B3n)](#instalación)
- [[Uso](https://chatgpt.com/?temporary-chat=true#uso)](#uso)
- [[Comandos](https://chatgpt.com/?temporary-chat=true#comandos)](#comandos)
- [[Contribuir](https://chatgpt.com/?temporary-chat=true#contribuir)](#contribuir)
- [[Licencia](https://chatgpt.com/?temporary-chat=true#licencia)](#licencia)

---

## Introducción
Barpsy es un asistente personal activado por voz diseñado para simplificar tareas como gestionar notas, enviar mensajes de WhatsApp, administrar contactos y eventos en el calendario, entre otros. Activado mediante la frase clave "Hey Barpsy," escucha los comandos y responde en consecuencia.

## Características
- **Activación por Voz**: Activado al decir "Hey Barpsy."
- **Integración con WhatsApp**: Envía mensajes a tus contactos.
- **Gestión de Notas**: Crea y lee notas mediante comandos de voz.
- **Gestión de Contactos**: Añade, elimina y administra contactos.
- **Eventos en el Calendario**: Crea y consulta eventos del calendario.
- **Integración con YouTube**: Busca y reproduce videos en YouTube.
- **Búsqueda en Google**: Realiza búsquedas en internet usando tu voz.
- **Lanzador de Aplicaciones**: Abre aplicaciones de escritorio mediante comandos de voz.

## Instalación

### Windows

Existen algunos binarios disponibles en la [[página de lanzamientos](https://github.com/HermaDC/releases)](https://github.com/HermaDC/releases).

### Construcción desde el código fuente

### Requisitos Previos
Asegúrate de que los siguientes elementos estén instalados en tu sistema:
- Python 3.7 o posterior
- `pip` (administrador de paquetes de Python)
- Conexión a internet para el reconocimiento de voz basado en Google API

### Pasos
1. Clona el repositorio:
   ```bash
   git clone https://github.com/your-repo/barpsy.git
   cd barpsy
   ```

2. Crea un entorno virtual (opcional pero recomendado):
    ```bash
    python -m venv venv
    source venv/bin/activate # En Windows: venv\Scripts\activate
    ```
3. Instala las dependencias:
    ```bash
    pip install -r requirements.txt 
    ```
4. Ejecuta el asistente:
    ```bash
    python main.py
    ```

## Uso
### Iniciar el Asistente:
Ejecuta el script:
```bash
python main.py
```
El asistente escuchará la frase de activación "Hey Barpsy."

### Dar Comandos:
Habla con claridad y Barpsy procesará y ejecutará tus comandos.

### Detener el Asistente:
Usa el comando "salir" o "adiós" para cerrar Barpsy.

## Comandos
A continuación, se presentan algunos de los comandos que puedes usar con Barpsy:

### Generales
- Activación: Di "Hey Barpsy."
- Salir: Di "Adiós" o "Salir."

### WhatsApp
- **"Enviar un mensaje."**
Barpsy te pedirá el destinatario y el contenido del mensaje.

### Notas
- **"Crear una nota."**
Barpsy te pedirá el contenido de la nota.
- **"Leer las notas."**
Barpsy leerá todas las notas guardadas.

### Contactos
- **"Crear un contacto."**
Barpsy te guiará para proporcionar el nombre, número de teléfono y correo electrónico.
- **"Eliminar un contacto."**
Especifica el nombre del contacto a eliminar.

### Calendario
- **"Crear un evento en el calendario."**
Proporciona el nombre del evento, la fecha y la hora.
- **"Leer el calendario."**
Barpsy enumerará los próximos eventos.

### YouTube
- **"Reproducir un video en YouTube."**
Barpsy te pedirá el video que quieres ver.

### Búsqueda en Google
- **"Buscar [tema] en Google."**
Barpsy devolverá y leerá los principales resultados de la búsqueda.

### Abrir Aplicaciones
- **"Abrir [nombre de la aplicación]."**
Lanza la aplicación especificada en tu sistema.

## Solución de Problemas
- **Micrófono no Detectado:** Asegúrate de que tu micrófono esté conectado y habilitado.
- **Problemas de Reconocimiento:** Verifica tu conexión a internet y asegúrate de que `speech_recognition` esté instalado.
- **Dependencias Faltantes:** Ejecuta `pip install -r requirements.txt` para asegurarte de que todas las dependencias estén instaladas.

## Contribuir
¡Las contribuciones son bienvenidas! Para contribuir:

1. Haz un fork del repositorio.
2. Crea una rama para tu funcionalidad:
    ```bash
    git checkout -b nombre-funcionalidad
    ```
3. Haz los cambios y confírmalos:
    ```bash
    git commit -m "Añadir nombre-funcionalidad"
    ```
4. Sube los cambios a la rama:
    ```bash
    git push origin nombre-funcionalidad
    ```
5. Abre un pull request.

## Licencia
Este proyecto está licenciado bajo la Licencia MIT. Consulta el archivo LICENSE para más detalles.