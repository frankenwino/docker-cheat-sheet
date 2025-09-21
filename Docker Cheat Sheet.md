# Images

| Command                       | Result                                     |
| ----------------------------- | ------------------------------------------ |
| docker pull nginx             | pulls the latest nginx image               |
| docker pull nginx:stable-perl | pulls the nginx image tagged `stable-perl` |
| docker images                 | lists the images                           |
| docker rmi `image name`       | deletes the image                          |

# Containers

| Command                                               | Result                                                                                                                 |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| docker run nginx                                      | if not exists, pulls the lastest nginx image and starts a new container                                                |
| docker ps                                             | lists the running containers                                                                                           |
| docker stop `container-name` _or_ `container id`      | stops the running container                                                                                            |
| docker ps -a _or_ \--all                              | lists all containers                                                                                                   |
| docker rm nginx `container-name` or `container id`    | deletes that container                                                                                                 |
| docker run -d nginx                                   | runs the container in detached mode i.e. you can use the terminal                                                      |
| docker run -d --name nginx-test nginx                 | starts an nginx container in detached mode with the name `nginx-test`                                                  |
| docker run -d --rm --name nginx-test nginx            | as above but removes the `nginx-test` container when it's stopped                                                      |
| docker run -d --rm -p 8081:80 --name nginx-test nginx | as above but maps local port 8081 to the container's port 80, so you can go to localhost:8081 and access the container |
| docker exec -it nginx-test /bin/bash                  | opens an interactive terminal inside the container. `exit` to quit                                                     |

# Volumes

| Command                                                           | Result                                                                                              |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| docker run -d --rm -p 8081:80 -v nginx-data:/usr/share/nginx/html | creates a persistent volume called nginx-data that maps to `/usr/share/nginx/html` in the container |
| docker volume list                                                | lists the volumes                                                                                   |

# Prepare the C# Application

The following command compiles the application and outputs the published files into the 'published' folder:

```bash
dotnet publish hello-docker.csproj -o published
```

On Windows, the default `dotnet publish` command generates a Windows-specific `hello-docker.exe` executable, which cannot run in a Linux-based container. To ensure only the cross-platform `.dll` and dependencies are published (and no Windows `.exe` is created), add `/p:UseAppHost=false` to the publish command:

```bash
dotnet publish hello-docker.csproj -o published /p:UseAppHost=false
```

# Dockerfile

Microsoft Learn guide [here](https://learn.microsoft.com/en-us/dotnet/core/docker/container-images).

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:9.0 # the image you want to use. Check the .csproj file

WORKDIR /app # sets /app as the working directory inside the container; the application will run from this directory

COPY published/ ./ # copies files from the local published/ folder into /app (the working directory set above). Can also be just '.' rather than './'

ENTRYPOINT [ "dotnet", "hello-docker.dll" ] # the command to run the application
```

# Building the Docker image

```bash
docker build -t hello-docker . # -t is 'tag'
```
