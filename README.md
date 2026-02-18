# EGPedia

![EGPedia Logo](egpediaweb/public/egpedia.png)

**EGPedia** es una enciclopedia educativa y open source sobre **Guinea Ecuatorial**, creada con fines informativos y educativos. El proyecto permite consultar artículos sobre historia, economía, actualidad y empresas del país, de manera similar a Wikipedia, pero en versión básica.

---

## 🌐 Tecnologías

- **Frontend:** React + Vite  
- **Routing:** React Router DOM  
- **Backend (opcional):** Python (Flask/FastAPI) si se requiere scraping o APIs  
- **Almacenamiento:** JSON estático  
- **Deploy:** Vercel para frontend, Render para backend (opcional)  

---

## 📂 Estructura del proyecto

```text
egpediaweb/
│
├─ public/
│  └─ egpedia.png
│
├─ src/
│  ├─ components/
│  │  ├─ Navbar.jsx
│  │  ├─ BlogList.jsx
│  │  └─ BlogDetail.jsx
│  │
│  ├─ data/
│  │  └─ posts.json
│  │
│  ├─ App.jsx
│  ├─ index.jsx
│  └─ styles.css
│
├─ package.json
└─ README.md
```

---

## 🚀 Instalación

1. Clonar el repositorio:

```bash
git clone https://github.com/Integris-GQ/egpedia.git
cd egpedia
```

2. Instalar dependencias:

```bash
npm install
```

3. Ejecutar la aplicación en modo desarrollo:

```bash
npm run dev
```

4. Abrir en el navegador:

```
http://localhost:5173
```

---

## 📝 Uso

- La página principal muestra una lista de artículos (**BlogList**).  
- Haciendo click en un artículo, se accede a su detalle (**BlogDetail**).  
- Los datos se cargan desde `src/data/posts.json`.  

**Nota:** Todos los artículos son de uso educativo y deben respetar los créditos de las fuentes cuando se haga scraping de texto público.

---

## 💻 Contribución

1. Fork del proyecto  
2. Crear rama con la nueva funcionalidad:

```bash
git checkout -b feature/nombre-funcionalidad
```

3. Commit de cambios:

```bash
git commit -m "Descripción del cambio"
```

4. Push a la rama:

```bash
git push origin feature/nombre-funcionalidad
```

5. Crear Pull Request en el repo principal

---

## 📄 Licencia

Este proyecto está bajo la licencia **MIT**.  
Ver `LICENSE` para más detalles.

---

## 🏷 Contacto

- **Integris GQ** – [https://integris-gq.com](https://integris-gq.com)  
- **Correo:** info@integris-gq.com
