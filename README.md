# SingularitySYS apt repository

Packages for SingularitySYS, served to apt: Parallax (https://github.com/noxilith/Parallax), Sigma File Manager and Ski.

- Sigma File Manager is free software under the GNU GPL v3 or later. This repository carries the unmodified upstream `.deb`;
  the source code is at https://github.com/aleksey-hoffman/sigma-file-manager (tag of the same version).
- Ski: https://github.com/ilyamiro/Ski

Use (SingularitySYS has this configured):

    sudo install -m 0644 singularity.gpg /etc/apt/keyrings/singularity.gpg
    # /etc/apt/sources.list.d/singularity.sources: Types: deb / URIs: https://noxilith.github.io/singularity-apt / Suites: trixie / Components: main / Signed-By: /etc/apt/keyrings/singularity.gpg
