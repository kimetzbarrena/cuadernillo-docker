- [Como poner en marcha los servicios](#como-poner-en-marcha-los-servicios)
    - [VSCODE](#vscode)
    - [Portainer](#portainer)
    - [Duplicati](#duplicati)
    - [Apache](#apache)
    - [Wordpress](#wordpress)
    - [DB](#db)
    - [Kali linux](#kali-linux)
    - [Uploader](#uploader)
    - [Firefox](#firefox)
    - [Obsidian](#obsidian)
    - [Libreoffice](#libreoffice)
    - [Jellyfin](#jellyfin)
# Como poner en marcha los servicios

### VSCODE
```yml
code:
    image: lscr.io/linuxserver/code-server:latest
    restart: always
    environment:
      PUID: 1000
      PGID: 1000
      TZ: Europe/Madrid
      PASSWORD: examplepass
    volumes:
      - ./:/config/workspace
      - code_config:/config
    ports:
      - "8443:8443"
    volumes:
    code_config:
```


### Portainer
```yml
Definición del servicio


  portainer:
    image: portainer/portainer-ce:latest
    restart: always
    ports:
      - "9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data
```

### Duplicati
```yml
duplicati:
    image: lscr.io/linuxserver/duplicati:latest
    container_name: duplicati
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Madrid
      - SETTINGS_ENCRYPTION_KEY=pon_algo_aquí
      - CLI_ARGS= #optional
      - DUPLICATI__WEBSERVICE_PASSWORD=micontraseña
    volumes:
      - ./duplicati:/config
      - ./micarpetasegura:/soruce/micarpetasegura

    ports:
      - 8200:8200
    restart: unless-stopped
```

### Apache 
```yml
  apache:
    image: httpd:2.4-alpine
    container_name: apache
    ports:
      - 8081:80
    volumes:
      - ./public:/usr/local/apache2/htdocs:ro
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost/ || exit 1"]
      interval: 10s
      timeout: 3s
      retries: 5
```

### Wordpress
```yml 
wordpress:
    image: wordpress
    restart: always
    
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: exampleuser
      WORDPRESS_DB_PASSWORD: examplepass
      WORDPRESS_DB_NAME: exampledb
    volumes:
      - wordpress:/var/www/html
  volumes:
  wordpress:
```




### DB
```yml

db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_DATABASE: exampledb
      MYSQL_USER: exampleuser
      MYSQL_PASSWORD: examplepass
      MYSQL_RANDOM_ROOT_PASSWORD: '1'
    volumes:
      - db:/var/lib/mysql
  volumes:
    db:
```



### Kali linux
```yml
 kali:
    image: kalilinux/kali-rolling
    container_name: kali
    restart: unless-stopped
    tty: true
    stdin_open: true
    cap_add:
      - NET_ADMIN
      - NET_RAW
```



### Uploader
```yml
uploader:
    image: filebrowser/filebrowser:v2.23.0
    container_name: uploader
    volumes:
      - ${RUTA_BASE}:/srv
      - filebrowser_db:/database
    ports:
      - "79:80"   
    restart: unless-stopped
    volumes:
    filebrowser_db:
```


### Firefox
```yml
  firefox:
    image: jlesage/firefox 
    ports:
      - "${PORT_FIREFOX}:5800"
    volumes:
      - firefox_config:/config:rw
      - ${RUTA_BASE}:/config/download
  volumes:   
  firefox_config:
```


### Obsidian
```yml
  obsidian:
    image: lscr.io/linuxserver/obsidian:latest
    container_name: obsidian  
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=Etc/UTC
    volumes:
      - obsidian_config:/config
      - ${RUTA_BASE}:/data
    ports:
      - "3001:3000"
      rametrizan. Usad variables.
      - "3001:3000" 
    shm_size: "1gb"
    restart: unless-stopped
  volumes:
  obsidian_config:
```



### Libreoffice
```yml
  libreoffice:
    image: lscr.io/linuxserver/libreoffice:latest
    container_name: libreoffice
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=Etc/UTC
    volumes:
      - libreoffice_config:/config
      - ${RUTA_BASE}:/data
    ports:
      - "3002:3000" 
      - "3002:3000" 
    shm_size: "1gb"
    restart: unless-stopped
  volumes:  
  libreoffice_config:
```


### Jellyfin
```yml
  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    ports:
      - "${PORT_JELLYFIN}:8096"
    environment:
      - TZ=Etc/UTC
    volumes:
      - jellyfin_config:/config
      - ${RUTA_BASE}:/media
    restart: unless-stopped

volumes:
  jellyfin_config:
```