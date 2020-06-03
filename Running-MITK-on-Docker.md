# Steps

1. Download & install Docker Desktop [link](https://www.docker.com/products/docker-desktop).
2. Download `Dockerfile` to a project directory (e.g., `~/Developer/mitk`).
3. Make a subdirectory (e.g., `mkdir ~/Developer/mitk/dnn`). This subdirectory can be persisted across Docker containers. Download `Ubuntu 18.04 executable (with Python support)` at [link](https://github.com/MIC-DKFZ/MITK-Diffusion) to the subdirectory.
4. `cd ~/Developer/mitk` and `docker build .` to build a new image.
5. `docker images` and copy the `IMAGE ID` of the most recent image, which you built in Step 4.
6. `docker run -p 6080:80 -v /project_dir/dnn:/dnn -e USER=dnn -e PASSWORD=odf IMAGE_ID`
  - `/project_dir/dnn` is from Step 3, and `IMAGE_ID` is from Step 5.
  - `-p 6080:80` forwards port `80` of the container to `6080` of the host (i.e., your computer)
  - `-v /dir_host:/dir_container` mounts `/dir_host` in your computer to `/dir_container` in the container. You can use `-v myvol:/dir_container` to use a named volume managed by Docker.
  - `-e USER... -e PASSWORD` you need a non-root user to use MITK
7. In a browser, go to `http://127.0.0.1:6080`. You should see an Ubuntu desktop.
8. Open the terminal (at Home > System Tools > LXTerminal).
9. `cd /dnn`
10. `chmod +x ./MITK-Diffusion_ubuntu-18.04_Python.run`
11. `./MITK-Diffusion_ubuntu-18.04_Python.run`
12. In the installer, install MITK in a new folder in `/dnn` called `MitkDiffusion`. Complete the setup.
  - password for `sudo` is `odf`
13. `cd MitkDiffusion`
14. `./MitkDiffusion.sh`


