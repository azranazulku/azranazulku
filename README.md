[README-2.md](https://github.com/user-attachments/files/36565040/README-2.md)
## Hi, I'm Azra (or maybe you know me as cleopatra!)

One curious computer engineer working where **networks, systems and software** meet.
I have planned and commissioned microwave radio links and analysed 4G/5G coverage at Nokia,
and I like building the software around that kind of work, all the way down to emulators.

- Interested in RF propagation, coverage prediction, sandboxing and systems programming
- Applying machine learning to measured network data, with honest evaluation
- B.Sc. Computer Engineering, Atılım University (2026)
- Open to **network / telecom**, **software**, **AI / ML** and **cloud / DevOps** engineering roles
- Ankara, relocating to Istanbul · open to roles in Türkiye and Europe

### Featured projects

**[Bot Arena](https://github.com/azranazulku/bot-arena)**: a programming game where tank bots written
in C or Rust fight inside a RISC-V (RV32IM) emulator written for the project. The emulator is the sandbox:
bots reach the outside only through five system calls, every bot gets the same instruction budget per
turn, and the same seed always replays the same match. It passes 49 of the 51 official riscv-tests for
RV32I/M and is fuzzed in CI. The same engine runs in the browser as WebAssembly, and a full version with
GitHub login, an Elo ladder and network-isolated match runners runs on Docker Compose.
**[Play it in your browser](https://azranazulku.github.io/bot-arena/)**
`Rust` `RISC-V` `WebAssembly` `Angular` `Axum` `PostgreSQL` `Docker`

**[RF Coverage Survey](https://github.com/azranazulku/rf-coverage-project)**: a low cost wifi coverage
mapping system on a Raspberry Pi 4 with a GPS module, controlled from a phone app. It records signal
strength and position once per second, shows coverage live on a map and asks whether machine learning
really beats classical propagation models when it is tested fairly: four ML regressors against a
fitted log distance model, Okumura-Hata, COST-231 Hata and free space loss, under random and spatial
cross-validation, with learning curves and a measured noise floor.
`Python` `scikit-learn` `Flask` `Raspberry Pi` `GPS/NMEA` `RF`

### Other work

- **X-Cardia** (graduation project): multimodal deep-learning system that combines chest X-ray
  models with clinical data for cardiovascular risk prediction, served through a FastAPI backend.
- **Network operations automation at Nokia**: Power Apps and Power Automate tool that standardised
  data collection for field and planning engineers, with automated approvals and alerts.

### Experience

| Role | Focus |
|---|---|
| **Nokia**, Network Planning & Optimization Engineer Trainee | 2026 · 4G/5G RAN and IP transport planning, RF coverage and KPI analysis |
| **Nokia**, Microwave Engineering Trainee | 2025–2026 · microwave link budgets, frequency and path planning, Wavence commissioning (NSP, NFM-P) |
| **Business Intelligence Bridge**, Software Development Intern | 2024 · full-stack HR application (Angular, C#, PostgreSQL) |

### Toolbox

| Area | Tools and skills |
|---|---|
| **Networking & Telecom** | 4G/LTE & 5G RAN planning · RF coverage & capacity analysis · RF optimization · KPI monitoring · microwave link budget, frequency & path planning · TCP/IP · IP/MPLS · OSPF · BGP · VLAN · Nokia Wavence, NSP, NFM-P |
| **Systems & Security** | RISC-V · emulators · sandboxing untrusted code · fuzzing (cargo-fuzz) · OAuth · Linux · systemd · SSH |
| **AI & Machine Learning** | Python · scikit-learn · deep learning · computer vision · multimodal models · model evaluation (cross-validation, spatial CV, learning curves) · Gemini API · Azure AI |
| **Cloud & DevOps** | Docker · Docker Compose · Kubernetes · AWS · Azure · GitHub Actions CI · CodeQL, Bandit, pip-audit, Gitleaks, cargo-deny · Dependabot · Microsoft Power Platform |
| **Software & Data** | Python · Rust · C# · C++ · Java · TypeScript / Angular · WebAssembly · FastAPI · Flask · Axum · REST APIs · SQL · PostgreSQL · SQLite · Git · Agile/Scrum |
| **Hardware & IoT** | Raspberry Pi · Arduino · GPS / NMEA · serial communication · field data collection |
| **Languages** | Turkish (native) · English (C1) · German (A2) |

### Contact

[Portfolio](https://azranazulku.github.io) · [LinkedIn](https://www.linkedin.com/in/azranazulku/)
