## Digipal production 

- Accessible on : https://digipal.huma-num.fr/
- The current Digipal production is always on V2 and deployed on an Huma-num server. 
- Accessible from SSH login from @pastokes @saad-mhmd and @geourjoa
- Deployed from a single container. Data are mount on non root partition (can be source of problems)
- Will be soon updated and migrated to archetype v3

### Previous issues : 
- https://github.com/archetype-pal/frontend/issues/166


## Digipal preproduction 

- Accessible on : https://digipal.tetras-libre.fr/
- Hosted on Tétras Libre infrastructure (@geourjoa company). Can be accessed only from Tetras people.
- The deployment is a bit different from the deployment provided here. To deploy on Tetras infrastructure, we removed nginx container and use the already installed Traefik https://github.com/archetype-pal/infrastructure/tree/traefik-tetras-deploy