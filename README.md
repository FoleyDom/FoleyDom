# Hi, I'm Dom Foley 👋

### Full-Stack Developer && Infrastructure

[![Portfolio](https://img.shields.io/badge/Portfolio-domfoley.com-8A2BE2?style=plastic&logo=rss&logoColor=white)](https://domfoley.com/) [![Resume](https://img.shields.io/badge/Resume-PDF-23555f?style=plastic&logo=googledocs&logoColor=white)](https://www.domfoley.com/resume/Dom-Foley-Resume.pdf) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=plastic&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/domfoley/) [![Email](https://img.shields.io/badge/Email-dfoleydev%40gmail.com-D14836?style=plastic&logo=gmail&logoColor=white)](mailto:dfoleydev@gmail.com) ![Open to Work](https://img.shields.io/badge/Open%20to-Senior%20Full--Stack%20%2F%20DevOps-brightgreen?style=plastic)

I build web products end to end: typed PHP/Laravel and Go APIs, React/Next.js front ends, and the Docker + AWS infrastructure that ships them. Most recently I spent 3+ years on a high-traffic e-commerce platform at **Best Cigar Prices** (600K+ users, 200K+ ordering every month), where I built the Rewards Program solo and grew into a key role managing the AWS infrastructure behind it.

I got my start with **100Devs** in 2022, building full-stack apps with remote teams through shared repos, pull requests, and code review. On one of them, a MERN-stack Twitch Streamer Tool: I refactored legacy server-side logic and built a random viewer-pick feature end to end, with safeguards so the picked user couldn't be impersonated.

- 🛠️ Outside work: always updating [Cashtrakd](https://cashtrakd.com/), writing monthly-ish, and slowly over-engineering a home lab
- 📫 Reach me at **dfoleydev@gmail.com**

## 📈 Recent Impact

- Built the customer Rewards Program solo in about six weeks: customer front end, admin and customer service tools, cron jobs, backend logic, and email platform API integration, on a LAPP stack (Linux, Apache, PostgreSQL, PHP) serving **600,000+** users
- Traced a slow call New Relic kept flagging in the in-house receiving software to an N+1 query, then rewrote it to hold items in memory and run one query at submit. Page load dropped from **10+ seconds to under 4**, and items received rose about **42%** the following week
- Stood up Docker and Kubernetes environments on AWS, cutting release time by **up to 35%**
- Wrote AWS CLI automation for deployments and backups, saving the team **~5 hours/week**
- Built a Docker image of the development environment to make onboarding easier for the whole team

## 🚀 Featured Projects

**[EasyScores](https://easyscores.laravel.cloud/) — Mobile-First Sports Tracker** An NBA, NFL, and MLB tracker that leads with the score: live scores, box scores, standings, and a favorite-teams home screen, designed, built, and deployed solo. A provider-agnostic data layer over ESPN's public API uses state-based caching, request coalescing, and stale-on-failure fallback, so concurrent viewers share one upstream call and the app stays up when ESPN doesn't. Covered by about 170 tests. Check out the [Write-up](https://www.domfoley.com/writings/easyscores-a-scoreboard-that-leads-with-the-score).  
`Laravel 13` `Inertia` `React 19` `TypeScript` `Tailwind CSS v4` `Fortify` `PHPStan` `Laravel Cloud`

**[Cashtrakd](https://cashtrakd.com/) — Continuous Budget App** Personal budgeting app built on Laravel and Next.js; containerizing with Docker for Kubernetes deployment (in progress).  
`PHP 8.4` `Laravel 13` `Next.js` `PostgreSQL` `Docker` `Kubernetes`

## ✍️ Personal Writings

[Single Dad Soliloquies](https://singledadsoliloquies.domfoley.com) — Short personal essays on raising two very different kids as a single dad, plus whatever else comes up once the house is quiet. Two-minute reads, posted when there's something to say. Latest: Debugging in Production, on parenting a system that shipped with no documentation.  
`Next.js`

## 🧰 Tech Stack

**Languages** — PHP · JavaScript · TypeScript · Go · SQL  
**Frameworks** — Laravel · CodeIgniter · React · Next.js · Inertia · jQuery  
**Cloud & DevOps** — AWS · Docker · Kubernetes · Terraform · Linux · Apache · CI/CD (GitHub Actions)  
**Data & Tools** — PostgreSQL · Git · New Relic · PHPStan  

<p align="left"> <img src="https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=fff&style=plastic" alt="PHP Badge"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000&style=plastic" alt="JavaScript Badge"> <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=fff&style=plastic" alt="TypeScript Badge"> <img src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=fff&style=plastic" alt="Go Badge"> <img src="https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=fff&style=plastic" alt="Laravel Badge"> <img src="https://img.shields.io/badge/CodeIgniter-EF4223?logo=codeigniter&logoColor=fff&style=plastic" alt="CodeIgniter Badge"> <img src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=000&style=plastic" alt="React Badge"> <img src="https://img.shields.io/badge/Next.js-000?logo=nextdotjs&logoColor=fff&style=plastic" alt="Next.js Badge"> <img src="https://img.shields.io/badge/Inertia-9553E9?logo=inertia&logoColor=fff&style=plastic" alt="Inertia Badge"> <img src="https://img.shields.io/badge/jQuery-0769AD?logo=jquery&logoColor=fff&style=plastic" alt="jQuery Badge"> <img src="https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=fff&style=plastic" alt="AWS Badge"> <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=fff&style=plastic" alt="Docker Badge"> <img src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=fff&style=plastic" alt="Kubernetes Badge"> <img src="https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=fff&style=plastic" alt="Terraform Badge"> <img src="https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=000&style=plastic" alt="Linux Badge"> <img src="https://img.shields.io/badge/Apache-D22128?logo=apache&logoColor=fff&style=plastic" alt="Apache Badge"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=fff&style=plastic" alt="PostgreSQL Badge"> <img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=fff&style=plastic" alt="Git Badge"> <img src="https://img.shields.io/badge/CI%2FCD-2088FF?logo=githubactions&logoColor=fff&style=plastic" alt="CI/CD Badge"> <img src="https://img.shields.io/badge/New%20Relic-1CE783?logo=newrelic&logoColor=000&style=plastic" alt="New Relic Badge"> </p>

---

**Let's connect** — [Portfolio](https://domfoley.com/) · [Resume](https://www.domfoley.com/resume/Dom-Foley-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/domfoley/) · [Email](mailto:dfoleydev@gmail.com)
