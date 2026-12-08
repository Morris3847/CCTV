# Domicilio

Es el servidor principal: corre Frigate, Caddy, el servidor de la VPN y DuckDNS.

- frigate: contenedores de Frigate y Caddy. Caddy publica el portal por HTTPS en el puerto 443.
- wireguard/wg0.conf: va en /etc/wireguard/. Es el servidor de la VPN (10.8.0.1).
- sysctl/99-wg.conf: va en /etc/sysctl.d/ y permite reenviar paquetes.
- duckdns: duck.sh va en ~/duckdns/ y la línea de crontab.txt se agrega con crontab -e.

En los archivos se cambia <LLAVE> por la llave privada del equipo y <TOKEN> por el token de DuckDNS.

Para activar la VPN:

```
sudo sysctl --system
sudo systemctl enable --now wg-quick@wg0
```

En el router se reenvían al servidor los puertos UDP 51820 y TCP 443.
