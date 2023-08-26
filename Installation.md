## Installation

1. Install Docker tools:
    * Docker: <https://docs.docker.com/get-docker/>
    * Docker Compose: <https://docs.docker.com/compose/install/>
    * Verify that Docker is running by running `docker ps` from a shell. If it
      shows, "CONTAINER ID   IMAGE     COMMAND" on the first line, then it is
      running. If it says, "cannot connect to Docker daemon," then Docker is not
      running.
2. Download docker-compose.yml for TRAM, using [this
   link](https://raw.githubusercontent.com/center-for-threat-informed-defense/tram/787143e4f41f40e4aeb72d811a9d4297c03364d9/docker/docker-compose.yml)
   or using curl:

    ```shell
    $ curl -O https://raw.githubusercontent.com/center-for-threat-informed-defense/tram/787143e4f41f40e4aeb72d811a9d4297c03364d9/docker/docker-compose.yml
    ```

3. If desired, edit the settings in `docker-compose.yml`. See
   [docker/README.md](docker/README.md) for more information.
4. Use Docker Compose to start the TRAM containers.
    * Run this command from the same directory where you downloaded
      `docker-compose.yml`.
        ```shell
        $ docker-compose up
        ```
    * The first time you run this command, it will download about 1GB of Docker
      images. This requires a connection to the internet. If your environment
      does not have a connection to the internet, refer to [Air Gap
      Installation](#air-gap-installation).
    * Once the images are downloaded, TRAM will do a bit of initialization. The following output lines indicate that TRAM is ready to use:
        ```
        tram_1   | [2022-03-30 16:18:44 +0000] [29] [INFO] Starting gunicorn 20.1.0
        tram_1   | [2022-03-30 16:18:44 +0000] [29] [INFO] Listening at: http://0.0.0.0:8000 (29)
        ```
    * _Note: the log shows the IP address 0.0.0.0, but TRAM requires connections to use one of the hostnames defined in the `ALLOWED_HOSTS` environment variable._

5. Navigate to <http://localhost:8000/> and login using the username and
   password specified in `docker-compose.yml`.
   ![TRAM Web UI Login Page](https://user-images.githubusercontent.com/2951827/129959436-d36e8d1f-fe74-497e-b549-a74be8d140ca.png)

6. To shut down TRAM, type <kbd>Ctrl+C</kbd> in the shell where `docker-compose
   up` is running.

### Air Gap Installation

If you are unable to pull images from Docker Hub (i.e. due to corporate
firewall, airgap, etc.), it is possible to download the images and move them
onto the Docker host manually:

1. Pull the images onto a machine that is able to access Docker Hub:

    ```shell
    $ docker pull ghcr.io/center-for-threat-informed-defense/tram:latest
    $ docker pull ghcr.io/center-for-threat-informed-defense/tram-nginx:latest
    ```

2. Export the Docker images to compressed archive (`.tgz`) format:

    ```shell
    $ docker save ghcr.io/center-for-threat-informed-defense/tram:latest \
        | gzip > tram-latest.tgz
    $ docker save ghcr.io/center-for-threat-informed-defense/tram-nginx:latest \
        | gzip > tram-nginx-latest.tgz
    ```
3. Confirm that the images were exported correctly.

    ```shell
    ls -lah tram*.tgz
    -rw-r--r--  1 johndoe  wheel   345M Feb 24 12:56 tram-latest.tgz
    -rw-r--r--  1 johndoe  wheel   9.4M Feb 24 12:57 tram-nginx-latest.tgz
    ```

4. Copy the images across the airgap.
   - _This step will depend on your deployment environment, of course._

5. Import the Docker images on the Docker host.

    ```shell
    $ docker load < tram-latest.tgz
    $ docker load < tram-nginx-latest.tar.gz
    ```

6. Confirm that the images were loaded on the Docker host.

    ```shell
    $ docker images | grep tram
    ghcr.io/center-for-threat-informed-defense/tram-nginx   latest    8fa8fb7801b9   2 weeks ago    23.5MB
    ghcr.io/center-for-threat-informed-defense/tram         latest    d19b35523098   2 weeks ago    938MB
    ```

7. From this point, you can follow the main installation instructions above.

## Installation Troubleshooting

### \[97438\] Failed to execute script docker-compose

If you see this stack trace:

```shell
Traceback (most recent call last):
  File "docker-compose", line 3, in <module>
  File "compose/cli/main.py", line 81, in main
  File "compose/cli/main.py", line 200, in perform_command
  File "compose/cli/command.py", line 60, in project_from_options
  File "compose/cli/command.py", line 152, in get_project
  File "compose/cli/docker_client.py", line 41, in get_client
  File "compose/cli/docker_client.py", line 170, in docker_client
  File "docker/api/client.py", line 197, in __init__
  File "docker/api/client.py", line 221, in _retrieve_server_version
docker.errors.DockerException: Error while fetching server API version: ('Connection aborted.', ConnectionRefusedError(61, 'Connection refused'))
[97438] Failed to execute script docker-compose
```

Then most likely reason is that Docker is not running and you need to start it.