

## Debugging with Docker

1. See logs: 
```
docker logs -f [container_id]
```
2. Start an interactive bash session
```
docker exec -it [container_id] bash
```
  Then exit with `exit`
3. Inspect container's metadata
```
docker inspect [container_id]
```