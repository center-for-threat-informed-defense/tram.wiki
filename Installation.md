# Web Application

1. Install Docker tools:
    * Docker: <https://docs.docker.com/get-docker/>
    * Docker Compose: <https://docs.docker.com/compose/install/>
    * Verify that Docker is running by running `docker ps` from a shell. If it
      shows, "CONTAINER ID   IMAGE     COMMAND" on the first line, then it is
      running. If it says, "cannot connect to Docker daemon," then Docker is not
      running.
2. Download the latest [`docker-compose.yml`](https://github.com/center-for-threat-informed-defense/tram/blob/main/docker/docker-compose.yml) from the GitHub repo, or run this command to download it from the command line:

    ```shell
    $ curl -LO https://github.com/center-for-threat-informed-defense/tram/raw/main/docker/docker-compose.yml
    ```

3. Edit the settings in `docker-compose.yml`. See
   [Environment Variables](#environment-variables) for more information.
4. Use Docker Compose to start the TRAM containers.
    * Run this command from the same directory where you downloaded
      `docker-compose.yml`:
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

5. Navigate to <http://localhost:8000/> and login using the username `djangoSuperuser` and
   the password that you specified in `docker-compose.yml`.
   ![Screenshot 2023-08-27 at 7 26 18 PM](https://github.com/center-for-threat-informed-defense/tram/assets/320904/1da07cce-7d7b-4deb-8e0c-0b87ce1b9e9c)

6. To shut down TRAM, type <kbd>Ctrl+C</kbd> in the shell where `docker-compose
   up` is running.

# Environment Variables

The following variables can be customized in your `docker-compose.yml`.

<table>
  <thead>
    <tr>
      <th>Variable</th>
      <th>Required<th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>ALLOWED_HOSTS</code></td>
      <td>Yes<td>
      <td>A list of hostnames that TRAM can be served from.</td>
    </tr>
    <tr>
      <td><code>DJANGO_SUPERUSER_USERNAME</code></td>
      <td>Yes<td>
      <td>The username for the TRAM super user (the default account you sign in with).</td>
    </tr>
    <tr>
      <td><code>DJANGO_SUPERUSER_PASSWORD</code></td>
      <td>Yes<td>
      <td>The password for the TRAM super user.</td>
    </tr>
    <tr>
      <td><code>DJANGO_SUPERUSER_EMAIL</code></td>
      <td>Yes<td>
      <td>The email address for the TRAM super user. (Not used in pratice, doesn't need to be a real address.)</td>
    </tr>
    <tr>
      <td><code>DATA_DIRECTORY</code></td>
      <td>No<td>
      <td>Any ML data and DB data is stored at the path indicated at this environment variable. Defaults to <code>./data</code>.</td>
    </tr>
    <tr>
      <td><code>SECRET_KEY</code></td>
      <td>No<td>
      <td>
        A cryptographic secret used by Django. This secret can be generated using this command:
        <code>$ python3 -c "import secrets; print(secrets.token_urlsafe())"</code>
        If not provided, then a random secret is created at startup.
      </td>
    </tr>
    <tr>
      <td><code>DEBUG</code></td>
      <td>No<td>
      <td>Set to `true` or `yes` to enable Django debug mode, otherwise debug mode is disabled.</td>
    </tr>
  </tbody>
</table>

# Air Gap Installation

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

# Troubleshooting

## \[97438\] Failed to execute script docker-compose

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