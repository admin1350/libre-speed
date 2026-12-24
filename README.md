# libre-speed
```yml
services:
  librespeed:
    image: lscr.io/linuxserver/librespeed:latest
    container_name: librespeed
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Moscow
      - PASSWORD=my_secret_password
      - DB_TYPE=sqlite
    volumes:
      - ./config:/config
    ports:
      - "8085:80"
    restart: unless-stopped
```
