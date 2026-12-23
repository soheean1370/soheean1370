<div align="center">
  <img src="./assets/header.svg" width="100%" alt="Sohee An, AI backend developer"/>

  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=3000&pause=1000&color=E28BA5&center=true&vCenter=true&width=620&height=36&lines=AI+backend+developer;team+lead+of+ZIPSA+%40+PRE-SOMA+2026;OCR%2C+LLM+and+FastAPI+into+services+that+run" alt="typing intro"/>

  <p>
    <a href="https://soheean1370.github.io"><img src="https://img.shields.io/badge/Portfolio-F7D6E0?style=flat-square&logo=githubpages&logoColor=7A5C58" alt="Portfolio"/></a>
    <a href="mailto:soheean1370@gmail.com"><img src="https://img.shields.io/badge/Email-FFE6D2?style=flat-square&logo=gmail&logoColor=7A5C58" alt="Email"/></a>
    <a href="https://velog.io/@soheean1370/posts"><img src="https://img.shields.io/badge/Velog-DCEFD6?style=flat-square&logo=velog&logoColor=7A5C58" alt="Velog"/></a>
    <a href="https://blog.naver.com/soheean1370"><img src="https://img.shields.io/badge/Naver%20Blog-DCEFD6?style=flat-square&logo=naver&logoColor=7A5C58" alt="Naver Blog"/></a>
  </p>
</div>

<br/>

### ./whoami

<p align="center">
  <img src="./assets/terminal.svg" width="92%" alt="terminal: whoami"/>
</p>

> **lab** &nbsp; Undergrad researcher at [PNU CV Lab](https://pnucvlab.github.io), studying novel view synthesis: turning one selfie to a new angle while keeping it the same person.

<p align="center"><img src="./assets/divider.svg" width="60%"/></p>

### ./featured

<table>
  <tr>
    <td>

#### 🏠 ZIPSA (집사) &nbsp;<a href="https://myzipsa.org"><img src="https://img.shields.io/badge/live-myzipsa.org-F4A7B9?style=flat-square" alt="myzipsa.org"/></a>

<sub>2026.11 ~ 2026.12 &nbsp;|&nbsp; PRE-SOMA &nbsp;|&nbsp; team lead, AI backend &nbsp;|&nbsp; team of 4</sub>

A lease safety checker for students and first-time renters in Busan. Upload a lease, and it shows a checklist of jeonse fraud risks and the special clauses worth double-checking. It started as a monthly-rent contract reviewer and grew into deposit-risk checks after talking with lawyers.

**What I built**
- **Contract analysis API** in FastAPI, in three steps: `/ocr`, `/extract`, `/review`. Compared OCR engines before choosing one, and designed the result JSON schema.
- **Stateless AI server.** It never touches the DB and reads files from S3 into memory. Spring calls it asynchronously and stores status and results. Runs on its own EC2, sized from measured CPU and RAM usage.
- **Jeonse fraud risk engine.** A rule-based checklist that combines the property register, public price APIs and the deposit. Each item gets a clear pass or check verdict instead of a single "risky" label, following lawyers' advice.
- **Evaluation.** Built an answer set from known fraud cases and normal listings, and measured how often the engine agrees with it.

**Domain check**
Cold-emailed law firms in Busan and met 4 lawyers. Their question, "how is this different from pasting the contract into a general AI?", turned the project toward an engine built on real evidence data.

**What I learned**
- The edge over general AI comes from domain data and clear criteria, not the model.
- Define the answer set and the metric first, or you can't improve the engine.
- When legal responsibility is involved, show the evidence and the criteria, not a verdict.

<img src="https://img.shields.io/badge/Python-FFE6D2?style=flat-square&logo=python&logoColor=7A5C58"/>
<img src="https://img.shields.io/badge/FastAPI-FFE6D2?style=flat-square&logo=fastapi&logoColor=7A5C58"/>
<img src="https://img.shields.io/badge/OCR-FFE6D2?style=flat-square"/>
<img src="https://img.shields.io/badge/LLM%20API-FFE6D2?style=flat-square&logo=openai&logoColor=7A5C58"/>
<img src="https://img.shields.io/badge/AWS%20EC2%2C%20S3-FFE6D2?style=flat-square&logo=amazonwebservices&logoColor=7A5C58"/>
<img src="https://img.shields.io/badge/Docker-FFE6D2?style=flat-square&logo=docker&logoColor=7A5C58"/>

</td>
  </tr>
</table>

<p align="center"><img src="./assets/divider.svg" width="60%"/></p>

### ./projects

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/soheean1370/FireGenerators">FireGenerators</a></b><br/>
      <sub>2025, team of 6, level test and data</sub><br/><br/>
      Financial literacy coach. An adaptive test checks your level first, then GPT-5 writes a 3-sentence report and picks content for you.<br/><br/>
      <img src="https://img.shields.io/badge/FastAPI-FFE6D2?style=flat-square&logo=fastapi&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/Supabase-FFE6D2?style=flat-square&logo=supabase&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/GPT--5-FFE6D2?style=flat-square&logo=openai&logoColor=7A5C58"/>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/GOORM-team-02/ocr-price-compare">EatWise</a></b><br/>
      <sub>2025, team of 4, AI OCR</sub><br/><br/>
      Reads product and nutrition info from a shelf label photo. I picked the OCR engine by measuring CER on labeled images (PaddleOCR vs EasyOCR).<br/><br/>
      <img src="https://img.shields.io/badge/OpenCV-F7D6E0?style=flat-square&logo=opencv&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/PaddleOCR-F7D6E0?style=flat-square"/>
      <img src="https://img.shields.io/badge/Gemini-F7D6E0?style=flat-square&logo=googlegemini&logoColor=7A5C58"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/CountryJob/Server-Backend">FarmForYou</a></b><br/>
      <sub>2025, goorm hackathon, AI</sub><br/><br/>
      Farm job matching. Speak a job post, Whisper writes it, and a hybrid recommender matches farms with workers.<br/><br/>
      <img src="https://img.shields.io/badge/PyTorch-E2DAF5?style=flat-square&logo=pytorch&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/Whisper-E2DAF5?style=flat-square&logo=openai&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/FastAPI-E2DAF5?style=flat-square&logo=fastapi&logoColor=7A5C58"/>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/soheean1370/Qroom">Qroom</a></b> <a href="https://q-room.vercel.app/"><img src="https://img.shields.io/badge/live-F4A7B9?style=flat-square" alt="live"/></a><br/>
      <sub>2026, team of 2, frontend</sub><br/><br/>
      Anonymous questions for offline lectures. Join with a 4-digit code or QR, no login.<br/><br/>
      <img src="https://img.shields.io/badge/Supabase%20Realtime-D6E8F7?style=flat-square&logo=supabase&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/Vercel-D6E8F7?style=flat-square&logo=vercel&logoColor=7A5C58"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/The-5th-PNU-Convergence-SW-Hackathon/PNUSW-2024-team-02">WithPNU</a></b> <img src="https://img.shields.io/badge/honorable%20mention-FFE6D2?style=flat-square" alt="award"/><br/>
      <sub>2024, PNU SW hackathon, team lead and backend</sub><br/><br/>
      All the student discounts around campus in one app, with school email sign-in and crawled partner notices on a map.<br/><br/>
      <img src="https://img.shields.io/badge/Kotlin-DCEFD6?style=flat-square&logo=kotlin&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/Firebase-DCEFD6?style=flat-square&logo=firebase&logoColor=7A5C58"/>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/soheean1370/Group-11">Review Star Rating</a></b><br/>
      <sub>2024, PNU SW study, PyTorch model</sub><br/><br/>
      Predicts a star rating from review text alone, served behind a Django web app.<br/><br/>
      <img src="https://img.shields.io/badge/PyTorch-F2DCE6?style=flat-square&logo=pytorch&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/transformers-F2DCE6?style=flat-square&logo=huggingface&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/Django-F2DCE6?style=flat-square&logo=django&logoColor=7A5C58"/>
    </td>
  </tr>
</table>

<p align="center"><img src="./assets/divider.svg" width="60%"/></p>

### ./toolkit

<table>
  <tr>
    <td><b>lang</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-FFE6D2?style=flat-square&logo=python&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/C++-FFE6D2?style=flat-square&logo=cplusplus&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/C-FFE6D2?style=flat-square&logo=c&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/Kotlin-FFE6D2?style=flat-square&logo=kotlin&logoColor=7A5C58"/>
    </td>
  </tr>
  <tr>
    <td><b>vision, ML</b></td>
    <td>
      <img src="https://img.shields.io/badge/PyTorch-F7D6E0?style=flat-square&logo=pytorch&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/TensorFlow-F7D6E0?style=flat-square&logo=tensorflow&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/OpenCV-F7D6E0?style=flat-square&logo=opencv&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/Hugging%20Face-F7D6E0?style=flat-square&logo=huggingface&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/NumPy-F7D6E0?style=flat-square&logo=numpy&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/Pandas-F7D6E0?style=flat-square&logo=pandas&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/scikit--learn-F7D6E0?style=flat-square&logo=scikitlearn&logoColor=7A5C58"/>
    </td>
  </tr>
  <tr>
    <td><b>LLM, backend</b></td>
    <td>
      <img src="https://img.shields.io/badge/RAG-E2DAF5?style=flat-square&logo=readthedocs&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/LangChain-E2DAF5?style=flat-square&logo=langchain&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/Prompt%20Engineering-E2DAF5?style=flat-square"/>
      <img src="https://img.shields.io/badge/FastAPI-E2DAF5?style=flat-square&logo=fastapi&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/Supabase-E2DAF5?style=flat-square&logo=supabase&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/Firebase-E2DAF5?style=flat-square&logo=firebase&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/AWS%20EC2%2C%20S3-E2DAF5?style=flat-square&logo=amazonwebservices&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/Docker-E2DAF5?style=flat-square&logo=docker&logoColor=7A5C58"/>
    </td>
  </tr>
  <tr>
    <td><b>tools</b></td>
    <td>
      <img src="https://img.shields.io/badge/Linux%20GPU%20server-D6E8F7?style=flat-square&logo=linux&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/Git-D6E8F7?style=flat-square&logo=git&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/VS%20Code-D6E8F7?style=flat-square&logo=visualstudiocode&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/Jupyter-D6E8F7?style=flat-square&logo=jupyter&logoColor=7A5C58"/>
      <img src="https://img.shields.io/badge/CLion-D6E8F7?style=flat-square&logo=clion&logoColor=7A5C58"/>
    </td>
  </tr>
</table>

<br/>

<div align="center">
  <img src="./assets/footer.svg" width="80%" alt="thanks for visiting"/>
</div>
