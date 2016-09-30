Running command 

```bash
docker run --name osmtogeojson -d -v "$PWD":/usr/src/app -w /usr/src/app --restart=always --expose 3000 --label traefik.frontend.entryPoints=http node node app.js
```
