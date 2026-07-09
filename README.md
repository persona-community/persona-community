# Persona Community

**Who do you need at the table?**

Every project has stakeholders who shape its success and rarely make it into the room. Regulators. Target customers. Communities most affected by a decision. People who are difficult to reach for logistical reasons. The Persona Community gives teams a way to bring all of them into design and development conversations, on demand.

This repository is the core technical and research layer of the Persona Community framework. The project website lives at [PersonaCommunity.ai](https://PersonaCommunity.ai).

---

## What It Does

The Persona Community is a community-co-created, open-source platform for building and working with AI-supported personas grounded in real community data. Each persona is developed from authentic voices, curated through a transparent applied research protocol, and structured so teams can query, test, and improve their designs in consultation with the people those designs affect.

Personas in the Persona Community live as voices at a shared round table inside an AI-supported space for conversation and design. Teams can enter that space, ask questions, test ideas, sketch new policies or features, and see how different personas respond in real time, side by side. Because the AI can surface patterns, tensions, and blind spots across the whole table, participants can iteratively refine their plans in consultation with personas. This round table structure turns the Persona Community into a practical engine for inclusive co-design, where community-grounded perspectives help shape decisions before they become practice.

---

## Use Cases

The framework fits naturally wherever decisions affect people who are hard to convene:

- **Civic and policy development** — exploring how a mobility change, benefits redesign, or zoning decision affects elders with limited digital access, immigrants navigating systems in a second language, or rural households with irregular income
- **Product and service co-design** — surface how a feature or policy reads to your least-served user before it ships
- **Organizational planning** — bring in perspectives from communities, competitors, regulators, and future users at the earliest stages of strategy

---

## Applied Research Protocol

The personas in this project are built on a transparent applied research protocol designed to meet the standards of researchers, practitioners, and community members who may disagree with conclusions but will not question the process. The protocol covers:

- Ethical and inclusive data collection standards
- Narrative analysis and coding methodology
- Community validation and review cycles
- Disagreement and appeal mechanisms
- Data provenance and attribution practices

The full protocol is documented in [`/docs/research-protocol.md`](docs/research-protocol.md). The `persona-research` repository hosts the notebooks, datasets, and working papers that grow from this protocol.

---

## Repository Structure

```
persona-community/
├── README.md
├── LICENSE                    (MIT)
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── CITATION.cff
├── CHANGELOG.md
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── workflows/
├── src/
│   └── persona_community/
│       ├── core/
│       ├── demos/             (includes Claude Demo)
│       └── utils/
├── docs/
│   ├── overview.md
│   ├── architecture.md
│   ├── research-protocol.md
│   └── roadmap.md
├── notebooks/
├── tests/
├── requirements.txt
└── environment.yml
```

---

## Getting Started

> Setup and installation instructions will be added here as the project matures. In the meantime, see [`CONTRIBUTING.md`](CONTRIBUTING.md) for how to get involved.

---

## Demos

The `src/persona_community/demos/` directory includes working demonstrations of the framework. The Claude Demo, developed by a contributing team member, is the first of these and illustrates how personas can be queried inside an AI-supported conversation environment.

---

## Team

This is an active team project. Core contributors are listed in [`CONTRIBUTORS.md`](CONTRIBUTORS.md). New collaborators are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for how to join the work.

**Project team:

** Nicky Hickman, is a product and innovation leader with >25 years’ international experience in technology, specialising in digital identity, personal data, digital trust and inclusion. Her work spans applied research, product development and delivery across telco, financial services, media and utilities. Nicky serves as co-chair of the Decentralized Trust Graph Working Group at the Trust over IP Foundation and is a former Trustee of the Sovrin Foundation. She is a named inventor on analytics patents and has published peer-reviewed research on self-sovereign identity, digital governance and worker vulnerability in global supply chains. She combines commercial rigour with a passion for new tech and its possibilities.

** Jez Goldstone is a cybersecurity strategist and innovator with more than 25 years of experience in financial services, digital identity, and enterprise security architecture. He served as Head of Cyber Security and Innovation at Barclays UK, where he led the development of the bank’s mobile app enrollment framework and is a named inventor of the Barclays Direct Call function, a security innovation now used by millions of customers. He holds additional patents in security systems and is the author of PAS499, the British Standards Institution’s code of practice for digital identification and strong customer authentication. Jez is currently founder of Illicit Labs, Innovator in Residence at the University of Manchester, and an active contributor to the Cloud Security Alliance. He brings deep expertise in trustworthy AI, privacy-enhancing technologies, and the applied governance of digital systems.

** Kelly Cooper, product developer, researcher, and systems builder working at the intersection of open-source technology, workforce development, and inclusive design. Former Vice Chancellor and Computer Information Systems faculty member in the California Community College system. President, Livable Wage Jobs (501c3). President, Open Source Ag (501c3). A decades-long focus on open access projects that serve underrepresented populations.

** Ioanna Noula, PhD, is a researcher and policy advisor specializing in children’s rights, digital citizenship, and the governance of online platforms. She holds a doctorate in Citizenship Education and has conducted research at UCL’s Institute of Education and LSE’s Department of Media and Communications, where she is a Visiting Fellow. She was a co-founder of the Internet Commission, which conducted the first independent trust and safety audits of major online platforms, and currently leads the Children’s Online Redress (COR) Sandbox, the first regulatory sandbox focused on children’s rights in digital environment supported by a global consortium and funded by Safe Online. Ioanna is also a Visiting Fellow at the UCD Centre for Digital Policy. Her work bridges rigorous academic scholarship and applied policy, consistently centering the voices of young people and communities in the design of digital systems.

---

## Project Links

| Resource | Link |
|---|---|
| Project website | [PersonaCommunity.ai](https://PersonaCommunity.ai) |
| GitHub Pages docs site | *(coming soon)* |
| Applied research repository | *(coming soon — `persona-research`)* |
| Project roadmap | *(link to GitHub Projects roadmap)* |

---

## License

This project is licensed under the [MIT License](LICENSE). The project is intentionally open during the build phase. A dual-licensing approach is planned as the framework matures, with the core remaining open.

---

## Citation

If you use this framework in your work, please cite it using the metadata in [`CITATION.cff`](CITATION.cff). GitHub will also surface a "Cite this repository" button on the sidebar once that file is in place.

---

## Status

This project is in active early development. The repository is public and open to signal transparency and invite collaboration. Expect frequent commits, evolving structure, and a growing research layer alongside the codebase.

