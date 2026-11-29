# Kenneth Osvaldo Barrera Orozco — Personal CV

<p align="left">
  <a href="https://kenneth-barrera-cv.web.app" target="_blank">
    <img src="https://img.shields.io/badge/Live%20CV-kenneth--barrera--cv.web.app-1d4f91?style=for-the-badge&logo=firebase&logoColor=white" alt="Live CV" />
  </a>
  <a href="https://kennethbarreraportafolio.web.app" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-Visit-242d3e?style=for-the-badge&logo=googlechrome&logoColor=d9ab4e" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/kenneth-osvaldo-barrera-orozco-623578250/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/Firebase%20Hosting-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase Hosting" />
</p>

Interactive, responsive web version of my personal Curriculum Vitae (**Full Stack Software Engineer**), built with pure semantic HTML5 and modern CSS3 — zero external frameworks, fast loading, and hosted on Firebase Hosting.

**Live URL:** [kenneth-barrera-cv.web.app](https://kenneth-barrera-cv.web.app)

---

## Highlights

- **Clean Two-Column Resume Layout**: Professional Summary, Work Experience with clickable live project links, Education, Contact Details, and visual Technical Skills bars.
- **Pure CSS Visual Polish**: Animated light-trail card border, subtle floating geometric shapes, and dot-grid background texture.
- **Responsive Design**: Adapts smoothly from desktop screens to tablets and mobile devices.
- **Print & PDF Friendly**: Dedicated `@media print` rules remove background animations and shadows for clean PDF exports.
- **Accessible Motion**: Respects `prefers-reduced-motion` user settings.

---

## Featured Projects in This CV

| Project | Role / Stack | Links |
| :--- | :--- | :--- |
| **GPS Tracker** | Satellite Tracking — React, Java, WebSockets | [Web](https://rastreo.gpstracker.mx/settings/devices) |
| **Tu Ruta** | Public Transit Live Tracking (Morelia) — Flutter | [Android](https://play.google.com/store/apps/details?id=com.gpstracker.turban_rastreo_combis&hl=es_MX&pli=1) · [iOS](https://apps.apple.com/mx/app/tu-ruta-transporte-p%C3%BAblico/id6751210232) |
| **Moverte** | Mobile Telephony — Flutter, Laravel | [Web](https://movertemovil.com/landing) · [Android](https://play.google.com/store/apps/details?id=com.movert.movert_movil&hl=es_MX) · [iOS](https://apps.apple.com/mx/app/mover-t-m%C3%B3vil/id1625721964) |
| **Emite** | Electronic Invoicing (CFDI) — React, Node.js, Flutter | [Web](https://emite.com.mx/) · [Android](https://play.google.com/store/apps/details?id=com.gpstracker.emite_cfdi_app&hl=es_MX) · [iOS](https://apps.apple.com/mx/app/emite-factura-agenda-y-cobra/id6757446474) |
| **Smart Lunch** | Cafeteria Management — Flutter, Backend API | [Android](https://play.google.com/store/apps/details?id=com.ideapp.smart.lunch.smart_lunch&hl=es_MX) · [iOS](https://apps.apple.com/mx/app/smart-lunch/id6470789431) |
| **Tuner MX** | E-commerce Platform — PHP, SQL, Amazon & Mercado Libre APIs | [Web](https://tuner.mx/) |

---

## Project Structure

```text
personal-cv/
├── public/
│   ├── assets/
│   │   └── picture.jpg      # Profile photo
│   ├── index.html           # CV markup & content
│   └── styles.css           # Layout, animations, responsive & print styles
├── .firebaserc              # Firebase project alias (kenneth-barrera-cv)
├── firebase.json            # Firebase Hosting configuration
└── README.md
```

---

## Local Preview & Deployment

### Preview locally

Open `public/index.html` directly in your browser, or run a local server with Firebase CLI:

```bash
firebase serve
```

### Deploy to Firebase Hosting

```bash
firebase use kenneth-barrera-cv
firebase deploy
```

---

## Contact

- **Email:** [kennethbarreradev@gmail.com](mailto:kennethbarreradev@gmail.com)
- **Portfolio:** [kennethbarreraportafolio.web.app](https://kennethbarreraportafolio.web.app)
- **LinkedIn:** [Kenneth Osvaldo Barrera Orozco](https://www.linkedin.com/in/kenneth-osvaldo-barrera-orozco-623578250/)
- **Location:** Morelia, Michoacán, Mexico
