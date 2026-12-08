# Mastertek CCTV

Sistema para ver en un solo sitio las cámaras de la oficina y de la purificadora, con Frigate en el servidor del domicilio.

Servidor actual: https://mastertekcctv.duckdns.org

## Ubicación de las cámaras

Oficina, DVR Hikvision en 192.168.10.65:

- oficina_1: calle (canal 101, sub 102)
- oficina_2: entrada principal (canal 201, sub 202)
- oficina_3: cuarto principal (canal 301, sub 302)
- oficina_4: sala de juntas (canal 401, sub 402)

Purificadora, cámaras Steren:

- purificadora_1: 192.168.20.66
- purificadora_2: 192.168.20.67

Todas usan el puerto RTSP 554. En las Steren la ruta principal es /V_ENC_000 y la sub es /V_ENC_001.

## Setup

Se necesita Debian 13 con Docker y Docker Compose, video integrado Intel (/dev/dri/renderD128) y la VPN WireGuard activa para llegar a las redes de la oficina y la purificadora.

1. Clonar el repositorio y entrar a la carpeta de Frigate:

```
git clone https://github.com/Morris3847/CCTV.git
cd CCTV/Código/Domicilio/frigate
```

2. Crear el archivo .env y escribir los usuarios y contraseñas de las cámaras y del DVR:

```
cp .env.example .env
nano .env
```

3. Revisar que las IP de las cámaras en config/config.yml sean las correctas.

4. Levantar el contenedor:

```
docker compose up -d
```

Esto levanta Frigate y también Caddy, que publica el portal en el dominio.

5. La primera vez, la contraseña del usuario admin aparece en los registros:

```
docker compose logs frigate
```

6. Entrar a https://localhost:8971 desde el servidor.

La configuración de la VPN y de cada sitio está en la carpeta Docs.
