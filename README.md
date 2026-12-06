# Portfolio blavogiez.github.io

This repository is split into parts and encrypted, because it has to stay public for GitHub Pages (to keep access to the `blavogiez.github.io` domain). The CI/CD action then decrypts the content using the `ARCHIVE_KEY` secret and builds the site.

This encryption meets the repository's visibility requirement while limiting the exposure of personal documents tied to my portfolio and its git history, including files absent from the public build (such as an accidental commit, an old sensitive file, or private metadata).

## Deployment on blavogiez.fr

This repository also automatically deploys the site to my `blavogiez.fr` domain using the open-source container deployment / PaaS platform [Komodo](https://komo.do) hosted on my Proxmox infrastructure.
The site is containerized (with an optimized multi-stage build), and the domain is defined through [the container's Traefik labels](docker-compose.yml).

This site is then one application among others on my domain, automatically deployed through a declarative Git / GitOps approach (Komodo acts as a controller here). This deployment mainly serves as an example, since this approach is much more useful for more complex applications than static websites.

For more information on this approach, see [the repository's Komodo config](komodo.toml), [the shared Proxmox server configuration built in pairs](https://github.com/jobacogiez-org/proxmox-gitops), and [my practical/production implementation](https://github.com/blavogiez-org/proxmox-configuration).
