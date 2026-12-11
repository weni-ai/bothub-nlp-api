# Quickstart: validate the NGINX removal (bothub-nlp-api)

Run from the repository root, with Docker available.

## 1. Build the image from the branch

```bash
docker build -t bothub-nlp-api:no-nginx .
```

## 2. NGINX is gone, everything else is still there

```bash
docker run --rm --entrypoint sh bothub-nlp-api:no-nginx -c \
  'dpkg-query -W nginx nginx-common 2>&1; ls /usr/sbin/nginx 2>&1'
# expected: "no packages found matching ..." and "No such file or directory"
```

Compare the package list with the current image (optional but recommended):

```bash
docker run --rm --entrypoint sh bothubit/bothub-nlp-api:3.6.3 -c 'dpkg-query -W -f="${Package}\n" | sort' > /tmp/before.txt
docker run --rm --entrypoint sh bothub-nlp-api:no-nginx -c 'dpkg-query -W -f="${Package}\n" | sort' > /tmp/after.txt
diff /tmp/before.txt /tmp/after.txt   # only nginx packages and their private libraries may disappear
```

## 3. The application still loads

```bash
docker run --rm --entrypoint sh bothub-nlp-api:no-nginx -c \
  'cd /home/app && python -c "import bothub_nlp_api.app; print(\"imports ok\")"'
```

## 4. The default process starts and binds port 2657

```bash
docker run --rm -d --name nlp-check bothub-nlp-api:no-nginx
sleep 15; docker logs nlp-check 2>&1 | tail -20   # gunicorn "Listening at: http://0.0.0.0:2657"
docker rm -f nlp-check
```

(The container may exit if the bare environment lacks required settings or services; what matters is that no error mentions a missing package or library.)

## Success

- Step 2: no NGINX package or binary.
- Step 3: `imports ok`.
- Step 4: no error about missing packages.
