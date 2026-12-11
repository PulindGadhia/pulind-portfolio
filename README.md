# Pulind Gadhia | Developer Portfolio

<p align="center">
  <a href="https://pulindgadhia.dev">
    <img src="Assets/readme/hero-banner.svg" width="100%" alt="Pulind Gadhia portfolio banner with the headline Intelligent Builder">
  </a>
</p>

<p align="center">
  <a href="https://pulindgadhia.dev"><strong>Portfolio</strong></a> ·
  <a href="Assets/Resume/Pulind_CV.pdf">Résumé (PDF)</a> ·
  <a href="https://github.com/PulindGadhia">GitHub</a> ·
  <a href="https://www.linkedin.com/in/pulind-gadhia-00aab1327">LinkedIn</a>
</p>

This is my personal portfolio for projects in applied AI, audio engineering, civic technology, and post-quantum security. I’m Pulind Gadhia, an AI and machine learning student at Marwadi University and a Google Student Ambassador. The site brings together my selected work, experience, coding profiles, and contact information.

[Selected projects](#selected-projects) · [Architecture](#architecture) · [Local development](#local-development) · [Deployment](#deployment) · [Customization](#customization)

## Selected projects

| Project | What it does | Technologies |
| --- | --- | --- |
| [Qyverion](https://github.com/PulindGadhia/Qyverion) | Synchronizes desktop audio playback across multiple Bluetooth devices. | Python, PyQt6, PortAudio, NumPy |
| [Civix](https://github.com/PulindGadhia/Civix) | Helps residents report civic issues and track complaints. | Python, AI, HTML, CSS |
| [AI Voice Detector](https://github.com/PulindGadhia/ai-voice-detector) | Analyzes recordings to classify speech as human or AI-generated. | Python, TensorFlow, audio signal processing |
| [QuantumShield](https://github.com/PulindGadhia/quantumshield-pqc-scanner) | Assesses cryptographic weaknesses and post-quantum readiness. | Python, cryptography, post-quantum security |

## Architecture

The front end is a single HTML page with vanilla JavaScript and Tailwind CSS loaded from a CDN. Vercel serves the page and runs one Node.js function for GitHub profile data. LeetCode widgets and EmailJS run directly in the browser.

```mermaid
flowchart LR
    Browser["Portfolio in the browser"] --> Function["Vercel · /api/github"]
    Function --> GitHub["GitHub REST API"]
    Browser --> Badges["LeetCode badge API"]
    Browser --> Charts["GitHub and LeetCode chart providers"]
    Browser --> EmailJS["EmailJS contact form"]
```

| Integration | Behavior |
| --- | --- |
| GitHub profile | `GET /api/github` fetches the profile of `PulindGadhia` and forwards the upstream status and JSON. The page reads `public_repos`, `followers`, and `created_at`. It generates its own ranks and badges from those fields. The displayed contribution estimate uses `public_repos × 20 + followers × 5`. |
| Coding charts | The GitHub contribution graph and LeetCode stats card load as third-party images independently of the GitHub function and LeetCode badge request. |
| LeetCode badges | The browser requests badges from the Alfa LeetCode API. If the request fails, the page shows a predefined badge set. |
| Contact form | The EmailJS Browser SDK submits the form. The page shows a confirmation on success and re-enables the submit button on failure. |

The visual design uses thick borders, hard shadows, a high-contrast palette, and Space Grotesk paired with JetBrains Mono. Inline JavaScript handles the scroll indicator, cursor, and reveal animations. The page includes Open Graph and Twitter card metadata, Schema.org `Person` data, and Google Tag Manager.

### Repository layout

```text
.
├── index.html             # Page, styles, metadata, and coding stats UI
├── script.js              # EmailJS initialization and form submission
├── api/
│   └── github.js          # Vercel function for GitHub profile data
├── Assets/
│   ├── images/            # Profile photo, project images, and favicon
│   ├── readme/            # Portfolio graphics for the README
│   └── Resume/
│       └── Pulind_CV.pdf  # Downloadable résumé
└── README.md
```

## Local development

```bash
git clone https://github.com/PulindGadhia/pulind-portfolio.git
cd pulind-portfolio
```

### Static preview

With Python 3, serve the page and assets from the project root.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000). In this mode, the GitHub stats and badges that depend on `/api/github` display error states. The page still loads its external fonts, styles, and widgets when their services are reachable.

### Preview with the GitHub function

1. Install Node.js with npm and create an ignored `.env.local` file in the repository root with a valid GitHub personal access token.

   ```dotenv
   GITHUB_TOKEN=replace_with_your_token
   ```

2. Start Vercel’s local development server. Follow the CLI prompts to link a Vercel project if needed. [Vercel CLI documentation](https://vercel.com/docs/cli/dev)

   ```bash
   npx vercel dev --listen 3000
   ```

3. Open [localhost:3000](http://localhost:3000) and check that the function returns a GitHub profile response.

   ```bash
   curl -fsS http://localhost:3000/api/github
   ```

Keep `GITHUB_TOKEN` in the server environment. The Node.js handler reads it through `process.env.GITHUB_TOKEN`. The site’s EmailJS public key, service ID, and template ID are configured separately in [script.js](script.js).

## Deployment

1. Import the GitHub repository into Vercel and use the repository root as the project root.
2. Select the **Other** framework preset. This project serves static files from the root and needs no custom build command. Vercel runs [api/github.js](api/github.js) as a Node.js function. [Vercel Node.js runtime](https://vercel.com/docs/functions/runtimes/node-js)
3. Add `GITHUB_TOKEN` to the Vercel environments that need GitHub stats, then deploy. Redeploy after changing environment variables. [Vercel environment variables](https://vercel.com/docs/environment-variables)
4. Open the deployed page on desktop and mobile. Check the project links, résumé download, and `/api/github` response. For contact-form verification, use an EmailJS template configured to deliver to your test inbox.

## Customization

| To change | Edit |
| --- | --- |
| Biography, experience, or project cards | Update [index.html](index.html) and put project images in [Assets/images](Assets/images). |
| Theme, typography, or motion | Edit the inline Tailwind configuration, CSS, and interaction scripts in [index.html](index.html). |
| GitHub profile | Update the upstream username in [api/github.js](api/github.js) and the profile and contribution-chart links in [index.html](index.html). |
| LeetCode profile | Update the badge request username, profile link, and stats image URL in [index.html](index.html). |
| Contact form | Set your EmailJS public key, service ID, and template ID in [script.js](script.js). Match the template variables to the form field names `name`, `email`, and `message`. [EmailJS form documentation](https://www.emailjs.com/docs/sdk/send-form/) |
| Résumé or domain | Replace the [résumé PDF](Assets/Resume/Pulind_CV.pdf). For a domain change, update the canonical URL, social metadata, and JSON-LD in [index.html](index.html). |

## Contact

[gadhia.pulind@gmail.com](mailto:gadhia.pulind@gmail.com) · [LinkedIn](https://www.linkedin.com/in/pulind-gadhia-00aab1327) · [LeetCode](https://leetcode.com/u/PulindGadhia8558/)
