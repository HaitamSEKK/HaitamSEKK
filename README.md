<div align="center">

<!-- SIGNATURE BANNER: Architectural Obsidian & Burnished Gold — Geometric Mathematics to Neural Tensor -->
<!-- (Swap to ./assets/hero-banner.svg if you prefer the animated vector version) -->
<img src="./assets/hero-banner-ai.png" alt="Haitam Sekkouri — AI Engineering, Data Science & Consulting" width="100%" />

<br/><br/>

<a href="https://www.linkedin.com/in/haitam-sekkouri"><img src="./assets/btn-linkedin.svg" alt="LinkedIn — Haitam Sekkouri" height="30" /></a>&nbsp;<a href="mailto:haitam.sekkouri@centrale-casablanca.ma"><img src="./assets/btn-email.svg" alt="Email Haitam Sekkouri" height="30" /></a>&nbsp;<a href="https://github.com/HaitamSEKK/Helpflow-ai-customer"><img src="./assets/btn-flagship.svg" alt="Flagship Project — HelpFlow AI" height="30" /></a>&nbsp;<a href="https://www.centrale-casablanca.ma/"><img src="./assets/btn-school.svg" alt="École Centrale Casablanca" height="30" /></a>

</div>

<br/>

<div align="center">
  <img src="./assets/about-card.svg" alt="Executive Profile — Haitam Sekkouri" width="100%" />
</div>

<br/>

<div align="center">
  <img src="./assets/ai-architecture.svg" alt="Plate 01 — End-to-End AI Engineering Architecture" width="100%" />
</div>

<br/>

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</div>

## Selected Systems & Case Studies

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 · <a href="https://github.com/HaitamSEKK/Helpflow-ai-customer">HelpFlow AI Customer</a></h3>
      <sub><code>OPEN-SOURCE FLAGSHIP</code> · <code>PRODUCTION AI PLATFORM</code></sub>
      <br/><br/>
      Modular AI customer-support platform engineered for zero-hallucination reliability and human governance.
      <ul>
        <li><b>Decoupled Stack:</b> FastAPI REST API + Streamlit SaaS UI + n8n orchestrated via Docker Compose.</li>
        <li><b>Hybrid Agent:</b> Multi-step Tool Calling (Groq API), Markdown RAG with strict abstention, and deterministic offline NLP fallback.</li>
        <li><b>Production Guardrails:</b> Human-in-the-Loop (HITL) escalation, DNS email verification, atomic JSON persistence (<code>os.replace</code>), and <b>21 passing automated tests</b>.</li>
      </ul>
      <code>Python</code> <code>FastAPI</code> <code>Pydantic</code> <code>RAG</code> <code>Groq</code> <code>Streamlit</code> <code>n8n</code> <code>Docker</code>
    </td>
    <td width="50%" valign="top">
      <h3>02 · CAPFlow — Banking HR Continuity</h3>
      <sub><code>INNOVATION PROJECT</code> · <code>PARTNER: BMCI</code></sub>
      <br/><br/>
      Operational continuity and HR decision-support platform co-designed for banking operations.
      <ul>
        <li><b>Consulting Framing:</b> Stakeholder workshops (employees, managers, HR) and market benchmark (SAP SuccessFactors, AG5).</li>
        <li><b>Explainable Engine:</b> Deterministic replacement-recommendation algorithm based on skills and operational capacity.</li>
        <li><b>Local AI Extraction:</b> Privacy-preserving medical certificate parsing via <b>Qwen-3</b> (<b>5/5 fields in 1.54s</b>) with role-based access control.</li>
      </ul>
      <code>Python</code> <code>Django</code> <code>PostgreSQL</code> <code>Qwen-3</code> <code>Design Thinking</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 · <a href="https://github.com/HaitamSEKK/morocco-education-powerbi-crispdm">Morocco Education &amp; Socio-Economic BI</a></h3>
      <sub><code>DATA ANALYTICS</code> · <code>CRISP-DM · PBIP / TMDL</code></sub>
      <br/><br/>
      End-to-end public-sector analytics study on Morocco's education system and territorial/gender disparities.
      <ul>
        <li><b>Official Open Data:</b> <b>31 indicators</b> (2002–2025, continuous 2018–2024 series) sourced from MEF, HCP, MENPS &amp; MESRSI.</li>
        <li><b>Semantic Modeling:</b> Power Query ETL, star-schema data model, and <b>11 custom DAX measures</b>.</li>
        <li><b>Executive Delivery:</b> 5-page interactive Power BI dashboard covering access, equity, budget allocation, and graduate unemployment.</li>
      </ul>
      <code>Power BI</code> <code>PBIP / TMDL</code> <code>DAX</code> <code>Power Query</code> <code>Star Schema</code> <code>CRISP-DM</code>
    </td>
    <td width="50%" valign="top">
      <h3>04 · <a href="https://github.com/Adegal16/CODING-WEEK">CardioAI</a> &amp; AQUA-SENS</h3>
      <sub><code>APPLIED MACHINE LEARNING</code> · <code>CLINICAL &amp; IOT</code></sub>
      <br/><br/>
      Predictive modeling across healthcare decision support and embedded environmental monitoring.
      <ul>
        <li><b><a href="https://github.com/Adegal16/CODING-WEEK">CardioAI</a> (Coding Week · Contributor):</b> EDA on 299 heart-failure records (68%/32% imbalance) and <b>leak-free preprocessing</b> (80/20 Train/Test split strictly prior to SMOTE) in a team ML/SHAP clinical app.</li>
        <li><b>AQUA-SENS (Learning by Doing):</b> Autonomous water-quality monitoring robot (Raspberry Pi / Arduino) predicting potability with <b>CatBoost</b> and <b>LSTM</b>.</li>
      </ul>
      <code>Pandas</code> <code>Scikit-learn</code> <code>SMOTE</code> <code>SHAP</code> <code>CatBoost</code> <code>LSTM</code> <code>Raspberry Pi</code>
    </td>
  </tr>
</table>

<details>
<summary><b>Technical Appendix — HelpFlow AI Zero-Hallucination &amp; HITL Architecture</b></summary>
<br/>

```text
  [Streamlit UI :8501] / [n8n Webhook :5678]
                     │  HTTP / JSON
                     ▼
        ┌──────────────────────────┐    os.fsync + os.replace    ┌────────────────────┐
        │   FastAPI + Pydantic     │ ◄─────────────────────────► │ data/customers.json│
        │  CRUD · DNS Email Check  │                             └────────────────────┘
        └──────────────────────────┘
                     │
                     ▼
   ┌───────────────────────────────────────────────────────────────┐
   │  CustomerIntelligenceAgent (RAG + Tool Calling + Fallback)    │
   │  1. Markdown RAG Retriever (min_score threshold -> abstention)│
   │  2. Groq LLM Tool Loop (max 4 steps, strict schema validation)│
   │  3. Deterministic Local NLP Fallback (if API unavailable)     │
   └───────────────────────────────────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        ▼                         ▼
   Low / Medium               High Urgency (HITL)
   Auto-Resolved        Pending Approval + n8n Alert
```

</details>

<br/>

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</div>

<br/>

<div align="center">
  <img src="./assets/tech-stack.svg" alt="Plate 02 — Verified Technical Specifications" width="100%" />
</div>

<br/>

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</div>

## Academic Foundation & Credentials

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Education &amp; Leadership</h4>
      <ul>
        <li><b>École Centrale Casablanca</b> — General Engineering Degree <i>(2025–Present)</i></li>
        <li><b>Club Centrale Tech</b> — Active Member <i>(Data track)</i></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Certifications</h4>
      <ul>
        <li><b>Claude Academy: AI Fluency — Framework &amp; Foundations</b> — Anthropic <i>(Dec 2026)</i></li>
        <li><b>AI For Everyone (L'IA pour tous)</b> — DeepLearning.AI <i>(Sep 2026)</i></li>
        <li><b>Intermediate Excel: Data Modeling, Analysis &amp; Dashboards</b> — Knowledge Accelerators <i>(Sep 2026)</i></li>
        <li><b>Writing &amp; Publishing a Scientific Paper</b> — École Polytechnique <i>(Jun 2026)</i></li>
        <li><b>Google Project Management</b> — Google <i>(Dec 2025)</i></li>
      </ul>
    </td>
  </tr>
</table>

<br/>

<div align="center">
  <img src="./assets/footer.svg" alt="Haitam Sekkouri — Open to AI Engineering & Data Science Internships" width="100%" />
</div>
