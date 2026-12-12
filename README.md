# 👩‍💻 Aakriti Tamang — Tech Portfolio

> A personal portfolio showcasing my skills, projects, and journey as a developer and a rising AI enthusiast.

## 🚀 Live Demo

[Visit My Portfolio](https://akriti-portfolio-six.vercel.app/)

## 👋 About

A personal portfolio website built to showcase my development skills, technical projects, and background as a Computer Science student.

Currently focused on full-stack development (MERN) and exploring AI, with an interest in building practical applications and continuously improving my technical skills.

## 🛠️ Tech Stack

- **Framework:** React (`^19.2.4`)
- **Build Tool:** Vite (`^8.0.1`) with `@vitejs/plugin-react`
- **Styling:** Custom CSS (`src/portfolio.css`) with CSS variables, responsive layout (`@media (max-width: 768px)`), and Google Fonts (`Syne`, `DM Mono`)
- **Linting:** ESLint (`^9.39.4`) with `eslint-plugin-react-hooks` and `eslint-plugin-react-refresh`

## ✨ Features

- **Scroll-Aware Navbar:** Adds a blurred translucent background and border after scrolling past `40px`.
- **Reveal Animations:** Uses a custom `IntersectionObserver` (`useFadeIn.jsx`) to smoothly fade and slide sections into view once visible.
- **Data-Driven Content:** Skills (`src/data/skills.js`) and projects (`src/data/projects.js`) are separated from UI components for easy updates.
- **Interactive Contact Section:** Includes a controlled form (`name`, `email`, `message`) with a confirmation state (`"✓ Message Sent!"`), plus direct `mailto:` and social handle links.

## 📁 Project Structure

```text
myPortfolio/
├── index.html                  # App entry HTML, title, and inline emoji favicon
├── package.json                # Dependencies and npm scripts
├── vite.config.js              # Vite configuration
├── eslint.config.js            # ESLint flat configuration
└── src/
    ├── main.jsx                # React root mount and global CSS import
    ├── App.jsx                 # Page layout and scroll-state tracking for Navbar
    ├── portfolio.css           # Theme tokens, section styles, animations, responsive rules
    ├── components/
    │   ├── Navbar.jsx          # Fixed top navigation bar with scroll blur state
    │   ├── Hero.jsx            # Landing section with grid backdrop, intro, and CTAs
    │   ├── About.jsx           # Bio and background (MERN stack & AI/ML focus)
    │   ├── Skills.jsx          # Tech stack grid highlighting featured skills
    │   ├── Projects.jsx        # Project cards grid with tags and Live/GitHub links
    │   ├── Contact.jsx         # Direct email, social handles, and interactive contact form
    │   └── Footer.jsx          # Copyright and stack credit
    ├── data/
    │   ├── skills.js           # `skills` and `featured` arrays
    │   └── projects.js         # `projects` array
    └── hooks/
        └── useFadeIn.jsx       # `IntersectionObserver` hook and `<FadeIn>` wrapper component
```

## ⚙️ Getting Started

### 📋 Prerequisites

- Node.js (LTS recommended) and `npm`

### 💻 Installation & Development

```bash
# Install dependencies
npm install

# Start the Vite development server
npm run dev
```

## 📜 Available Scripts

| Script | Command | Description |
| --- | --- | --- |
| `dev` | `npm run dev` | Starts the local Vite dev server with HMR |
| `build` | `npm run build` | Builds the production bundle into `dist/` |
| `lint` | `npm run lint` | Runs ESLint across all `.js` and `.jsx` files |
| `preview` | `npm run preview` | Locally previews the production build |

## 🎨 Customization

- **Skills:** Edit `skills` and `featured` in `src/data/skills.js`. Skills included in `featured` use the secondary accent highlight.
- **Projects:** Add or update entries (`title`, `desc`, `tags`, `live`, `github`) in `src/data/projects.js`.
- **Theme Colors & Fonts:** Update CSS variables under `:root` in `src/portfolio.css` (`--bg`, `--surface`, `--border`, `--accent`, `--accent2`, `--text`, `--muted`).
- **Contact Info:** Update email and social links in `src/components/Contact.jsx`.

## 📬 Contact

- **GitHub:** [My Github](https://github.com/aakritee11)
- **LinkedIn:** [My LinkedIn](https://www.linkedin.com/in/aakriti-tamang-ab7728381/)
```

 
