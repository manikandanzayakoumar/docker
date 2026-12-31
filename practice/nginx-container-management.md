# Nginx Container Management

## 1. Pull Nginx Image

```bash
docker pull nginx
```

## 2. Check Docker Images

```bash
docker images
```

## 3. Create and Run Nginx Container

```bash
docker run -d --name my-nginx -p 8080:80 nginx
```

**Explanation:**
- `-d` – Run in background.
- `--name` – Container name.
- `-p 8080:80` – Host port 8080 maps to container port 80.
- `nginx` – Image name.

## 4. Check Running Containers

```bash
docker ps
```

## 5. Open Nginx in Browser

```text
http://localhost:8080
```

## 6. View Container Logs

```bash
docker logs my-nginx
```

## 7. Stop Container

```bash
docker stop my-nginx
```

## 8. Start Container

```bash
docker start my-nginx
```

## 9. Restart Container

```bash
docker restart my-nginx
```

## 10. Access Container

```bash
docker exec -it my-nginx bash
```

Exit the container:

```bash
exit
```

## 11. Inspect Container

```bash
docker inspect my-nginx
```

## 12. Remove Container

```bash
docker stop my-nginx
docker rm my-nginx
```

## 13. Remove Nginx Image

```bash
docker rmi nginx
```

Note: Remove the container before removing its image.

---

## Important Commands Summary

| Command | Purpose |
|---|---|
| `docker pull nginx` | Download image |
| `docker images` | List images |
| `docker run` | Create and run container |
| `docker ps` | List running containers |
| `docker logs` | View logs |
| `docker stop` | Stop container |
| `docker start` | Start container |
| `docker restart` | Restart container |
| `docker inspect` | Container details |
| `docker rm` | Remove container |
| `docker rmi` | Remove image |

## Practice Goal

Successfully create, run, stop, start, inspect and remove an Nginx container.

**Result:** Learned basic Nginx container management using Docker.