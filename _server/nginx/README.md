# Configuración nginx del VPS

Copia de las reglas propias de nginx para daizansoriano.com (VPS YunoHost de caminomedio.org). Jekyll no publica este directorio.

| Fichero | Ruta en el servidor |
| --- | --- |
| `redirects-wordpress.conf` | `/etc/nginx/conf.d/daizansoriano.com.d/my_webapp__3.d/redirects-wordpress.conf` |

`redirects-wordpress.conf` redirige con 301 las URL antiguas de WordPress: entradas con fecha (`redirect_from`), `/general` y los episodios de la antigua `/Audioteca/` (campo `source_url`). Se incluye dentro del `location /` de la app `my_webapp__3` y sobrevive a `yunohost app upgrade`.

Las entradas nuevas con `redirect_from` no se añaden solas: siguen funcionando con la página de redirección de Jekyll, pero para tener un 301 real hay que añadir aquí la línea y copiarla al servidor.

Para aplicar un cambio (como root, por Tailscale):

```bash
scp -P 2222 _server/nginx/redirects-wordpress.conf root@100.101.169.1:/etc/nginx/conf.d/daizansoriano.com.d/my_webapp__3.d/
ssh -p 2222 root@100.101.169.1 'chmod 640 /etc/nginx/conf.d/daizansoriano.com.d/my_webapp__3.d/redirects-wordpress.conf && nginx -t && systemctl reload nginx'
```
