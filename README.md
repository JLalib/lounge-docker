# 🐳 The Lounge: Cliente IRC web moderno y autoalojado

[![GitHub](https://img.shields.io/badge/GitHub-Repositorio-blue)](https://github.com/JLalib/lounge-docker)
[![Docker](https://img.shields.io/badge/Docker-Imagen-blue)](https://hub.docker.com/r/thelounge/thelounge)
[![License](https://img.shields.io/badge/Licencia-MIT-green)](https://github.com/JLalib/lounge-docker/blob/main/LICENSE)

## 📋 Descripción general

The Lounge es un cliente IRC web de código abierto pensado para self-hosting. Funciona como un “bouncer + cliente”: se queda conectado a los servidores IRC aunque cierres sesión, y cuando vuelves, retomas la conversación donde la dejaste.

## ✨ Características principales

The Lounge mete IRC en el siglo XXI sin complicaciones:

- **Funciones modernas en IRC**: notificaciones push, previews de enlaces, marcador de mensajes nuevos, etc.
- **Siempre conectado**: mantiene sesiones activas en servidores IRC incluso si estás offline.
- **Multiplataforma real**: corre donde haya un navegador (o Node.js si lo instalas nativo).
- **Interfaz responsive**: se adapta perfecto a PC, smartphone o tablet.
- **Experiencia sincronizada**: cambias de dispositivo y sigues exactamente donde estabas.

## 📋 Requisitos del sistema

- Docker y Docker Compose instalados
- Sistema operativo Linux (Ubuntu, Debian, etc.)
- Terminal
- Internet
- Puerto 9025 disponible (para acceder a la aplicación)

## 🐳 Instalación

### Docker Compose (Método recomendado)

Crea un archivo `docker-compose.yml` con el siguiente contenido:

```yaml
services:
  thelounge:
    image: ghcr.io/thelounge/thelounge:latest
    container_name: thelounge
    ports:
      - "9025:9000"
    restart: always
    volumes:
      - ./thelounge:/var/opt/thelounge
```

Luego, inicia el servicio:

```bash
docker compose up -d
```

## ⚙️ Configuración

Puedes ajustar los siguientes parámetros en el archivo `docker-compose.yml`:

- **puertos**: Cambia `"9025:9000"` por el puerto que desees (por ejemplo, `"8080:9000"`).
- **volúmenes**: Modifica la ruta `./thelounge` si deseas almacenar los datos en otra ubicación.

## 🚀 Primeros pasos

1. Crea el archivo `docker-compose.yml` con el contenido de arriba.
2. Levanta el contenedor: `docker compose up -d`
3. Accede a la aplicación en tu navegador: `http://IP_DEL_SERVIDOR:9025/`
4. Al entrar por primera vez, crea un usuario siguiendo las indicaciones en pantalla.

## 💡 Casos de uso

- **Uso personal de IRC**: Mantén tu cliente IRC siempre disponible desde cualquier dispositivo.
- **Acceso multiplataforma**: Usa IRC desde tu PC, smartphone o tablet con una experiencia consistente.
- **Sesiones persistentes**: Nunca pierdas una conversación, incluso si cierras el navegador o pierdes la conexión.
- **Personalización**: Instala temas y plugins desde npm para adaptar The Loungue a tus necesidades.

## 🔒 Acceso remoto seguro (opcional)

Si deseas acceder a The Lounge desde fuera de tu red local de forma segura, puedes usar un proxy inverso como Caddy o Nginx para obtener un certificado gratuito de Let's Encrypt.

### Configuración Caddyfile (ejemplo)
```caddy
thelounge.tudominio.com {
    reverse_proxy localhost:9025
    encode gzip
}
```

> **⚠️ Importante**: Asegúrate de que tu dominio apunte a la IP de tu servidor y que los puertos 80 y 443 estén abiertos para la validación de Let's Encrypt.

### Acceso remoto seguro
1. Obtiene un dominio y apúntalo a tu servidor.
2. Instala Caddy o Nginx en tu servidor.
3. Configura el proxy inverso para apuntar a `localhost:9025`.
4. Obtén un certificado SSL (Caddy lo hace automáticamente, Nginx requiere Certbot).
5. Accede a través de `https://tudominio.com`.

## 🛠️ Gestión y mantenimiento

### Ver registros
```bash
docker compose logs -f
```

### Actualizar a la última versión
```bash
docker compose pull
docker compose up -d
```

### Reiniciar servicios
```bash
docker compose restart
```

### Ver estado de salud
```bash
docker compose ps
```

### Limpiar y comenzar desde cero
```bash
docker compose down -v  # Elimina contenedores, redes y volúmenes
# Luego elimina la carpeta ./thelounge si quieres comenzar completamente limpio
```

## 📝 Licencia

Este proyecto se basa en [The Lounge](https://github.com/thelounge/thelounge) que está licenciado bajo la [MIT License](https://github.com/thelounge/thelounge/blob/main/LICENSE). La configuración y documentación proporcionada aquí está bajo la [MIT License](https://github.com/JLalib/lounge-docker/blob/main/LICENSE).

---

> ✨ **Nota**: Este repositorio contiene la configuración Docker y documentación extraída del tutorial de Genbyte: [Instalar The Lounge con Docker: tu cliente IRC web moderno y autoalojado](https://genbyte.blogspot.com/2025/12/instalar-lounge-con-docker-tu-cliente.html)