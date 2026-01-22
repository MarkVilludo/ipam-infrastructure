## 🧠 Important Rule (Exam-Safe)

✔ **Each microservice STILL has its own Dockerfile**  
✔ `ipam-infrastructure` only orchestrates  
✔ Services remain independent and deployable alone

This fully respects:

> “All microservices should be completely independent”

---

## ▶️ How to Run ALL in One Go

```bash
cd ipam-infrastructure
docker compose up --build
```

---

## 🌐 How to Access the Laravel Apps

Everything goes through the **gateway** on port **8000** (use `:8000` — `http://localhost/auth/` without the port will not work):

| App                                    | URL                         |
| -------------------------------------- | --------------------------- |
| **Gateway** (redirects `/` → `/auth/`) | http://localhost:8000/      |
| **Auth** (Laravel)                     | http://localhost:8000/auth/ |
| **IP Management** (Laravel)            | http://localhost:8000/ip/   |

- `http://localhost:8000/` and `http://localhost:8000/auth` redirect to `http://localhost:8000/auth/`.
- `http://localhost:8000/ip` redirects to `http://localhost:8000/ip/`.

**If `/` returns 302 but you get “This site can’t be reached” after redirect:** open **http://localhost:8000/auth/** directly. If that still fails, run `docker compose logs auth ip` and see [TROUBLESHOOTING.md](./TROUBLESHOOTING.md).
