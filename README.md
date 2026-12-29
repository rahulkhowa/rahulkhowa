<img src="./rahul.svg" width="100%" alt="Rahul Kumawat • Backend systems and AI infrastructure • IIT (BHU) Varanasi • PulseKV read path from TCP to parser to key store">

<p align="center">
  <a href="https://www.linkedin.com/in/rahul-kumawat-749898286/"><img src="https://img.shields.io/badge/LinkedIn-195FA7?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://codeforces.com/profile/rahul_k27"><img src="https://img.shields.io/badge/Codeforces-27364B?style=for-the-badge&amp;logo=codeforces&amp;logoColor=white" alt="Codeforces"></a>
  <a href="https://leetcode.com/u/codeme_rahul/"><img src="https://img.shields.io/badge/LeetCode-FFCA7B?style=for-the-badge&amp;logo=leetcode&amp;logoColor=151D27" alt="LeetCode"></a>
  <a href="https://github.com/rahulkhowa?tab=repositories"><img src="https://img.shields.io/badge/Repositories-70F2B0?style=for-the-badge&amp;logo=github&amp;logoColor=09151E" alt="All repositories"></a>
</p>

I’m Rahul, an Electrical Engineering student at IIT (BHU) Varanasi. At Siemens EDA, I built tools for log analysis, knowledge search and monitoring across 35+ hosts. These days, I’m exploring how databases recover from crashes and how AI assistants find the right evidence for an answer.

<h2 align="center">Featured projects</h2>

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/rahulkhowa/PulseKV">PulseKV ↗</a></h3>
An in-memory database that serves concurrent TCP clients, expires stale keys and replays writes after a restart.
<br><br><code>C++20</code> <code>TCP</code> <code>WAL</code>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/rahulkhowa/CircuitGPT">CircuitGPT ↗</a></h3>
A study assistant that searches electrical engineering notes and lab manuals, then cites the material behind each answer.
<br><br><code>FastAPI</code> <code>LangGraph</code> <code>Qdrant</code>
</td>
</tr>
<tr>
<td valign="top">
<h3><a href="https://github.com/rahulkhowa/Flight-Route-Optimization">Flight Route Optimization ↗</a></h3>
Exploring route selection by treating airports as nodes and flight connections as edges.
</td>
<td valign="top">
<h3><a href="https://github.com/rahulkhowa/DBMS-clinic-backend">Clinic Management ↗</a></h3>
A clinic application split into a database-backed service and a <a href="https://github.com/rahulkhowa/DBMS_Clinic_system_frontend">separate frontend</a>.
</td>
</tr>
</table>

<h2 align="center">Skills &amp; tools</h2>

<p align="center">
  <b>Languages</b><br><br>
  <img src="https://skillicons.dev/icons?i=cpp,py,ts,js,bash" alt="C++, Python, TypeScript, JavaScript, Bash"><br><br>
  <b>APIs &amp; web applications</b><br><br>
  <img src="https://skillicons.dev/icons?i=fastapi,flask,nextjs,react,tailwind" alt="FastAPI, Flask, Next.js, React, Tailwind CSS"><br><br>
  <b>Databases &amp; infrastructure</b><br><br>
  <img src="https://skillicons.dev/icons?i=postgres,redis,sqlite,docker,nginx,linux,git" alt="PostgreSQL, Redis, SQLite, Docker, Nginx, Linux, Git"><br><br>
  <b>AI &amp; retrieval</b><br>
  LangGraph · Qdrant · Sentence Transformers · FAISS
</p>

<h2 align="center">System design</h2>

| Design question | How I approached it |
| --- | --- |
| How does PulseKV decide what to remove? | A TTL determines when a key expires. LRU chooses which key to evict when the store reaches capacity. |
| What survives a crash? | PulseKV replays logged writes on startup. Flushing every write to disk improves durability at the cost of write latency. |
| How does CircuitGPT search a large document? | It indexes small passages for focused search and retrieves their surrounding context so the model can interpret the result. |

<p align="center">
  <a href="https://github.com/rahulkhowa/LLD_Notes"><b>Low-level design notes ↗</b></a> &nbsp; · &nbsp;
  <a href="https://github.com/rahulkhowa/LeetCode"><b>Algorithm practice ↗</b></a>
</p>

<h2 align="center">GitHub activity</h2>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=rahulkhowa&amp;theme=github-dark-blue&amp;hide_border=true&amp;background=0C1422&amp;ring=70F2B0&amp;fire=FFCA7B&amp;currStreakLabel=70F2B0" width="560" alt="Rahul’s total contributions, current streak and longest streak">
</p>

<a href="https://github.com/rahulkhowa?tab=overview"><img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=rahulkhowa&amp;bg_color=0c1422&amp;color=c0d1df&amp;line=70f2b0&amp;point=ffca7b&amp;area=true&amp;area_color=248361&amp;hide_border=true&amp;custom_title=Recent%20contributions" alt="Recent GitHub contributions by day"></a>

<p align="center"><a href="https://github.com/rahulkhowa?tab=overview">View contribution calendar</a> · <a href="https://github.com/rahulkhowa?tab=repositories&amp;sort=updated">Recently updated repositories</a></p>
