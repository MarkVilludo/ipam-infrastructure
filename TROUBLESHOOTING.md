# Troubleshooting Guide

## "This site can't be reached" Error

### Step 1: Check if containers are running

```bash
cd ipam-infrastructure
docker compose ps
```

All containers should show "Up" status.

### Step 2: Check gateway logs

```bash
docker compose logs gateway
```

Look for nginx startup messages and any errors.

### Step 3: Check auth service logs

```bash
docker compose logs auth
```

You should see:

- PHP-FPM: `ready to handle connections`
- Nginx: `nginx/1.x.x` and `start worker processes`

If you see errors about nginx config, the config file might be invalid.

### Step 4: Check IP service logs

```bash
docker compose logs ip
```

Same as above - should see PHP-FPM and nginx starting.

### Step 5: Test direct access to services

Test if auth service is responding directly:

```bash
docker compose exec auth wget -O- http://localhost:80
```

Test if IP service is responding:

```bash
docker compose exec ip wget -O- http://localhost:80
```

### Step 6: Test gateway can reach services

```bash
docker compose exec gateway wget -O- http://auth:80
docker compose exec gateway wget -O- http://ip:80
```

### Step 7: Check port binding

```bash
lsof -i :8000
```

Should show Docker or nginx listening on port 8000.

### Step 8: Restart services

If services aren't ready:

```bash
docker compose restart gateway auth ip
```

### Step 9: Rebuild if needed

If there are config issues:

```bash
docker compose down
docker compose build --no-cache auth ip
docker compose up -d
```

## Common Issues

### Issue: Nginx not starting in auth/ip containers

**Symptom**: Logs show PHP-FPM but no nginx messages.

**Solution**: Check nginx config syntax:

```bash
docker compose exec auth nginx -t
docker compose exec ip nginx -t
```

### Issue: Gateway can't connect to services

**Symptom**: Gateway logs show "502 Bad Gateway" or connection refused.

**Solution**: Ensure services are on the same network and wait for them to be ready:

```bash
docker compose up -d auth ip
# Wait 10-15 seconds
docker compose up -d gateway
```

### Issue: Port 8000 already in use

**Symptom**: Gateway container fails to start.

**Solution**: Change port in docker-compose.yml or stop the service using port 8000:

```bash
lsof -i :8000
# Kill the process or change port to 8001
```
