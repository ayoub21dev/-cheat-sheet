# ⚡ Balanced Cheat Sheet

## 🔹 MVC (Laravel)
- **MVC** = Model (data), View (UI), Controller (logic)  
- **Routes** → map URL to Controller  
- **Blade** → template engine  
- **Layout/Partials** → reusable structure  
- **Goal** → Home, Articles, Detail, About pages with named routes  

---

## 🔹 Git Branch Strategy (GitFlow)
- **main** → stable, production, tagged  
- **develop** → integration branch  
- **feature/** → new feature development  
- **release/** → prepare version  
- **hotfix/** → urgent production fix  
- **Rules** → squash merge, back-merge main → develop  

---

## 🔹 Cycle: Issue → Feature → PR
1. **Issue** → User Story + acceptance criteria  
2. **Branch** → `feature/<id>-<slug>`  
3. **Commits** → small, Conventional Commits, refs #ID  
4. **PR** → into develop, CI green, reviewed  
5. **Merge** → squash merge, issue auto-closed  

---

## 🔹 Clean Sync
- Update local `main` & `develop` daily  
- **Rebase** feature branch on `develop`  
- Push with `--force-with-lease`  
- Use **merge** only for release/hotfix back-merge  

---

## 🔹 Hardware & Performance
- **CPU** → runs programs (more cores = faster)  
- **RAM** → active memory (full = slow PC)  
- **Disk/SSD** → storage (SSD = faster boot/load)  
- **Motherboard** → connects all components  
- **Network Card** → Internet access  
- **Tools** → `msinfo32`, Task Manager → Performance tab  

---

## 🔹 Network & Connection
- **NIC** → Wi-Fi or Ethernet  
- **MAC** → unique hardware ID  
- **Ethernet cables** → Cat5e (1 Gb/s), Cat6 (10 Gb/s)  
- **Ping** → test connectivity (`ping 8.8.8.8`, `ping google.com`)  
- **Good setup** → stable 1 Gb/s, good cable, no packet loss  
