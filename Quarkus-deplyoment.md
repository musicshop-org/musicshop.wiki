***Image creation:***

**Prerequisites:**

Docker Desktop installed\
[Download](https://docs.docker.com/desktop/windows/install/)

**Process:**\
Run maven package task inside project

![image](https://user-images.githubusercontent.com/23013847/170871700-e1540519-b90b-4468-9654-6ccd915cee27.png)


Then run the following command to build the docker image:\
`docker build -f src\main\docker\Dockerfile.jvm -t <image-name> .`

Now save the image to a .tar file:\
`docker save -o <file-name>.tar <image-name>`
