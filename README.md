# Hello DevOps – Node.js + Docker + Dev Container

Ez a projekt egy egyszerű, HTTP-n elérhető „Hello world” alkalmazást mutat be, és végigvezet az alap DevOps lépéseken:

- kódkészítés  
- verziókövetés (trunk-based development)  
- buildelés  
- konténerizálás (Docker)  
- Dev Container használata (választott opció)

A projekt célja egy minimális, de minden követelményt teljesítő DevOps bemutató alkalmazás.

---

# 1. Alkalmazás

Az alkalmazás egy egyszerű Node.js HTTP szerver, amely a `http://localhost:8080` címen elérhető, és szöveges választ ad:

```
Hello DevOps from inside Docker & Dev Container!
```

A szerver futtatásához Node.js 18+ szükséges.

## Lokális futtatás

```bash
npm install
npm start
```

Az alkalmazás ezután elérhető:  
http://localhost:8080

---

# 2. Build

Ez az alkalmazás egy egyszerű, interpretált Node.js alkalmazás, ezért nincs szükség tényleges fordítási (compile) lépésre.  
A feladat elvárásainak megfelelően definiáltunk egy „build” parancsot:

```bash
npm run build
```

A build script a `package.json`-ben:

```json
"scripts": {
  "start": "node server.js",
  "dev": "node server.js",
  "build": "echo \"This simple Node.js app does not require compilation. Run 'npm install' to install dependencies.\""
}
```

---

# 3. Dockerizálás

A projekt tartalmaz egy `Dockerfile`-t, amelyből konténer image építhető.  
A konténer indulásakor automatikusan elindítja a Node.js alkalmazást.

## Docker image build

```bash
docker build -t hello-devops:v1 .
```

## Docker konténer futtatása

```bash
docker run --rm -p 8080:8080 hello-devops:v1
```

Ezután az alkalmazás itt érhető el:  
http://localhost:8080

---

# 4. Dev Container (Opció 1 – Kötelezően választandó feladat teljesítése)

A projekt tartalmaz egy `.devcontainer` mappát, amely lehetővé teszi, hogy a fejlesztőkörnyezet teljesen konténerizált legyen.

A Dev Container segítségével a projekt minden gépen ugyanabban a környezetben fut – nincs szükség helyi Node.js telepítésre.

A Dev Container a következő fájlokat tartalmazza:

- `.devcontainer/devcontainer.json`
- `.devcontainer/Dockerfile`

## 4.1. Fejlesztés Dev Containerben (VS Code)

1. Nyisd meg a projektet Visual Studio Code-ban.  
2. Telepítsd a következő bővítményt: **Dev Containers**  
3. Ctrl + Shift + P → *Dev Containers: Reopen in Container*  
4. A konténer felépül a `.devcontainer` konfiguráció alapján.  
5. A konténerben futtasd:

```bash
npm install
npm start
```

6. Az alkalmazás elérhető / kipróbálható lesz a...  
http://localhost:8080
...helyi hoszton!

## 4.2. Fejlesztés GitHub Codespaces-ben

1. GitHubon a repón belül kattints: **Code → Create codespace on main**  
2. A Codespaces automatikusan betölti a `.devcontainer` konfigurációt.  
3. Futtasd:

```bash
npm install
npm start
```

---

# 5. Git workflow – Trunk-Based Development

A fejlesztés trunk-based módszertan szerint zajlik.

## Ágstruktúra:

- **main** – a trunk (fő ág)  
- **feature/basic-http-server** – új funkciók fejlesztése

## Példa commit üzenetek:

- `feat: add basic Node HTTP server`
- `feat: add Dockerfile for containerization`
- `feat: add VS Code devcontainer configuration`
- `docs: update README with full documentation`

## Fejlesztési folyamat:

1. A munka egy rövid életű feature branchen kezdődik.  
2. A változások commitolva vannak.  
3. A branch visszamerge-lődik a `main` ágba.  
4. A `main` mindig stabil állapotú.

---

# 6. Beadás (Neptun)

A beadáshoz szükséges egy TXT fájl, amely tartalmazza a publikus GitHub repository linkjét:

```
GitHub repository URL:
https://github.com/dallara81/hello-devops
```

Ezt a TXT fájlt feltöltöttem a Neptunba.

---

# 7. Projekt struktúra

```
hello-devops/
├─ server.js
├─ package.json
├─ Dockerfile
├─ .gitignore
├─ .devcontainer/
│  ├─ devcontainer.json
│  └─ Dockerfile
└─ README.md
```

---

# 8. Összegzés

A projekt teljesíti:

 HTTP-s alkalmazás  
 build folyamat dokumentálva  
 trunk-based git workflow  
 Docker konténerizálás  
 Dev Container (kötelezően választott feladat)  
 projektstruktúra és dokumentáció rendben  