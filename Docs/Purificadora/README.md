# Purificadora

Esta computadora conecta la red de la purificadora (192.168.20.0/24) con el servidor del domicilio por la VPN (10.8.0.2).

- wireguard/wg0.conf: va en /etc/wireguard/.
- sysctl/99-wg.conf: va en /etc/sysctl.d/ y permite reenviar paquetes.

Se cambia <LLAVE> por la llave privada del equipo. Si la interfaz de red no se llama enp1s0, se cambia en PostUp y PostDown.

Para activar la VPN:

```
sudo sysctl --system
sudo systemctl enable --now wg-quick@wg0
```
