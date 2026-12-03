---
layout: home
---

<style>
  /* ── Reset & Base ── */
  body {
    margin: 0 auto;
    max-width: 900px;
    padding: 0 40px;
    background-color: #fdfdfd;
    line-height: 1.6;
    color: #333;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  }

  /* ── Navigation ── */
  .nav-bar {
    position: sticky;
    top: 0;
    width: 100vw;
    margin-left: calc(-50vw + 50%);
    background-color: rgba(255, 255, 255, 0.98);
    display: flex;
    justify-content: center;
    gap: 50px;
    padding: 20px 0;
    border-bottom: 1px solid #eee;
    box-shadow: 0 2px 10px rgba(0,0,0,0.05);
    z-index: 1000;
  }

  .nav-bar a {
    text-decoration: none;
    color: #444;
    font-weight: 600;
    font-size: 1.05rem;
    transition: color 0.2s ease;
  }

  .nav-bar a:hover {
    color: #007bff;
    border-bottom: 2px solid #007bff;
    padding-bottom: 4px;
  }

  /* ── Section Headings ── */
  h1[id] {
    scroll-margin-top: 80px;
    margin-top: 60px;
    border-bottom: 2px solid #f0f0f0;
    padding-bottom: 10px;
  }

  h2 { margin-top: 40px; color: #444; }

  hr {
    margin: 40px 0;
    border: 0;
    border-top: 1px solid #eee;
  }

  /* ── About Section ── */
  .about-container {
    display: flex;
    flex-wrap: wrap;
    gap: 40px;
    align-items: flex-start;
  }

  .about-text {
    flex: 2;
    min-width: 300px;
    line-height: 1.75;
    font-size: 1.05rem;
  }

  .about-image {
    flex: 1;
    min-width: 220px;
    display: flex;
    flex-direction: column;
    gap: 20px;
  }

  .about-image img {
    width: 100%;
    height: auto;
    border-radius: 16px;
    box-shadow: 0 8px 20px rgba(0,0,0,0.1);
    display: block;
  }

  /* ── Research Papers ── */
  .paper {
    margin-bottom: 2rem;
  }

  .paper-title {
    font-weight: 600;
    font-size: 1.05rem;
    color: #222;
  }

  .paper-authors {
    color: #666;
    font-size: 0.95rem;
    margin: 2px 0 6px;
  }

  .paper-status {
    display: inline-block;
    font-size: 0.78rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    padding: 2px 8px;
    border-radius: 4px;
    margin-bottom: 8px;
  }

  .status-draft      { background: #e8f4fd; color: #1a6fa8; }
  .status-proposal   { background: #edf7ed; color: #2e7d32; }
  .status-progress   { background: #fdf3e3; color: #b45309; }

  .paper-abstract {
    font-size: 0.95rem;
    color: #444;
    line-height: 1.7;
    margin-top: 6px;
  }

  details > summary {
    cursor: pointer;
    color: #007bff;
    font-size: 0.9rem;
    font-weight: 500;
    margin-top: 6px;
    list-style: none;
    user-select: none;
  }

  details > summary::-webkit-details-marker { display: none; }
  details > summary::before { content: "▸ "; }
  details[open] > summary::before { content: "▾ "; }

  /* ── Skills Section ── */
  .skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 24px;
    margin-top: 20px;
  }

  .skill-block h3 {
    font-size: 0.85rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: #888;
    margin: 0 0 8px;
  }

  .skill-block ul {
    margin: 0;
    padding-left: 1.1em;
    color: #444;
    font-size: 0.97rem;
    line-height: 1.8;
  }

  /* ── Back to Top ── */
  .back-to-top {
    display: inline-block;
    margin-top: 20px;
    font-size: 0.88rem;
    color: #aaa;
    text-decoration: none;
  }

  .back-to-top:hover { color: #007bff; }

  /* ── Footer ── */
  .site-footer {
    margin-top: 60px;
    padding: 30px 0 40px;
    border-top: 1px solid #eee;
    text-align: center;
    font-size: 0.88rem;
    color: #aaa;
  }

  .site-footer a {
    color: #666;
    text-decoration: none;
  }

  .site-footer a:hover { color: #007bff; }
</style>

<div class="nav-bar">
  <a href="#about">About</a>
  <a href="#research">Research</a>
  <a href="#skills">Skills</a>
  <a href="#cv">Education</a>
  <a href="#experience">Teaching & Experience</a>
</div>

Hi! I'm **Annika Brown**, a second-year Economics Ph.D. student at Utrecht University. My research focuses on early childhood education — access, program design, and impacts — with an emphasis on what works, for whom, and why. I also work on migration and refugee integration. You can reach me at [a.f.brown@uu.nl](mailto:a.f.brown@uu.nl) or download my CV [here](assets/Annika_Brown_CV.pdf).

---

<a name="about"></a>
<h1 id="about">About Me</h1>

<div class="about-container">
  <div class="about-text">
    My doctoral work centers on early childhood education: access, program design, and impacts in contexts where resources or opportunities are uneven. I study how early conditions shape later outcomes in school and the labor market, and I am particularly interested in what works, for whom, and why. I also have a research interest in migration and refugee integration.
    <br><br>
    I came to these questions through years of on-the-ground work with children, families, and marginalized communities — including refugees and people experiencing homelessness — beginning at age 15. I combine that practical experience with research, seeking solutions developed in collaboration with those affected.
    <br><br>
    Outside of research, you'll find me camping, hiking, kayaking, or on a horse.
  </div>
  <div class="about-image">
    <img src="{{ '/assets/pic.jpg' | relative_url }}" alt="Annika Brown">
    <img src="{{ '/assets/alaska.jpeg' | relative_url }}" alt="Backpacking in Alaska">
    <img src="{{ '/assets/horse.jpg' | relative_url }}" alt="Horseback riding in Kyrgyzstan">
  </div>
</div>

<a href="#" class="back-to-top">↑ Back to Top</a>

---

<a name="research"></a>
<h1 id="research">Research</h1>

## Working Papers

<div class="paper">
  <div class="paper-title">Sharing the Classroom: Spillovers of a Kindergarten Expansion on Children Already Enrolled</div>
  <div><span class="paper-status status-draft">Draft Available</span></div>
  <details>
    <summary>Abstract</summary>
    <div class="paper-abstract">
      Expanding access to school is usually judged by what it does for the children who gain access. I ask what it does to the children already enrolled. Using a randomized trial in Bulgaria that offered free kindergarten to Roma and Turkish communities with low enrollment, I follow children enrolled before randomization. After one year, incumbents score about a quarter of a standard deviation lower in numeracy in treated settlements than in control settlements; the effect on literacy is smaller and imprecise. Class size, teacher characteristics, and incumbents' own enrollment do not explain the gap, which is largest where six or more new children arrive. The children induced to enroll appear poorer than those who would have enrolled anyway. Evaluations that follow only entrants miss this cost. Expansions should plan for how new children join existing classrooms.
    </div>
  </details>
</div>

<div class="paper">
  <div class="paper-title">Constructed Outcomes: Measurement Models as Identification Assumptions</div>
  <div><span class="paper-status status-draft">Draft Available</span></div>
  <details>
    <summary>Abstract</summary>
    <div class="paper-abstract">
      Empirical economists often treat test scores as observed outcomes, although these measures are constructed from item responses under explicit psychometric assumptions. This paper examines how those assumptions shape policy-relevant inference in education experiments. Using item-level data from a randomized preschool-access intervention in Bulgaria, I compare Classical Test Theory (CTT) and Item Response Theory (IRT) scores constructed from identical responses across five developmental domains. At the mean, conclusions are stable: CTT and IRT scores are highly correlated and yield statistically similar intent-to-treat effects. In the tails, however, differences are substantively important — IRT produces greater dispersion, generating non-trivial re-ranking, disagreement in at-risk classification, and subgroup treatment-effect differences concentrated among minority children and children not enrolled at baseline. The policy implication is direct: average effects may appear robust while targeting conclusions are not. Sensitivity to scoring rules should be reported routinely as part of transparent policy analysis.
    </div>
  </details>
</div>

## Work in Progress

<div class="paper">
  <div class="paper-title">Does Childcare Improve Educational Outcomes? Evidence from the Netherlands</div>
  <div class="paper-authors">with Sönke Matthewes and Thomas van Huizen</div>
  <div><span class="paper-status status-proposal">Research Proposal</span></div>
  <details>
    <summary>Abstract</summary>
    <div class="paper-abstract">
      This project studies how childcare subsidies (<em>kinderopvangtoeslag</em>) in the Netherlands affect parents' childcare decisions, parental employment, and children's later school performance. Over the past two decades, the Dutch government has repeatedly changed childcare subsidies, altering affordability across different family types. We use these policy changes — combined with linked administrative data on childcare use, subsidies, parental income, and school test scores from grade 1 — to identify causal effects on childcare take-up, parental employment, and primary school outcomes. The findings will help policymakers understand how childcare subsidies support parental employment and child development, and whether the funding system contributes to more equal opportunities across socioeconomic backgrounds.
    </div>
  </details>
</div>

<div class="paper">
  <div class="paper-title">USAID Cuts and Child Development in Uganda</div>
  <div><span class="paper-status status-progress">In Progress</span></div>
</div>

## Previous Research

<div class="paper">
  <div class="paper-title">Are Sanctions Discriminatory?</div>
  <div class="paper-authors">2023–2024, with Purba Mukerji (Connecticut College)</div>
  <div class="paper-abstract">Assessing whether economic or legal sanctions disproportionately negatively impact low- and middle-income countries.</div>
</div>

<div class="paper">
  <div class="paper-title">Land Use Decisions in Connecticut</div>
  <div class="paper-authors">2023–2024, with Ronald Flores</div>
  <div class="paper-abstract">Data collection on over 500 land use decision-makers (zoning board members) to understand patterns and representation in Connecticut. Final report: <a href="https://cho.thehousingcollective.org/impact/participation-local-control-land-use-connecticut">The Room at the Table Report</a>.</div>
</div>

<div class="paper">
  <div class="paper-title">Ukrainian and Afghan Refugees in Denmark, Sweden, and Iceland's Labor Markets</div>
  <div class="paper-authors">2022–2023, Connecticut College, Honors Thesis</div>
  <div class="paper-abstract">Small-scale RCT examining labor market outcomes and integration policies for refugees across Nordic countries.</div>
</div>

<div class="paper">
  <div class="paper-title">Empathy in Toddlers: A Cross-Cultural Comparison of Prosocial Actions</div>
  <div class="paper-authors">2021–2022, Aarhus University & Connecticut College, Independent Study</div>
  <div class="paper-abstract">Observed and analyzed prosocial behaviors in toddlers across cultural contexts, with a focus on socioeconomic status.</div>
</div>

<div class="paper">
  <div class="paper-title">Financial Inclusion of the Underprivileged: Mobile Money</div>
  <div class="paper-authors">2021, Research Assistant with Purba Mukerji (Connecticut College)</div>
  <div class="paper-abstract">Data collection on mobile money usage and its effects on financial inclusion for low-income communities.</div>
</div>

<a href="#" class="back-to-top">↑ Back to Top</a>

---

<a name="skills"></a>
<h1 id="skills">Skills & Methods</h1>

<div class="skills-grid">
  <div class="skill-block">
    <h3>Fields</h3>
    <ul>
      <li>Applied Microeconomics</li>
      <li>Economics of Education</li>
      <li>Labor Economics</li>
      <li>Development Economics</li>
    </ul>
  </div>
  <div class="skill-block">
    <h3>Methods</h3>
    <ul>
      <li>Randomized Controlled Trials</li>
      <li>Difference-in-Differences</li>
      <li>Policy Evaluation</li>
      <li>Psychometric Methods (CTT, IRT)</li>
    </ul>
  </div>
  <div class="skill-block">
    <h3>Data</h3>
    <ul>
      <li>CBS Microdata (Netherlands)</li>
      <li>Linked Administrative Data</li>
      <li>Item-Level Assessment Data</li>
      <li>Survey & Field Data</li>
    </ul>
  </div>
  <div class="skill-block">
    <h3>Software</h3>
    <ul>
      <li>Stata (Advanced)</li>
      <li>R (Advanced)</li>
      <li>LaTeX (Advanced)</li>
      <li>Python (Basic)</li>
    </ul>
  </div>
</div>

<a href="#" class="back-to-top">↑ Back to Top</a>

---

<a name="cv"></a>
<h1 id="cv">Education</h1>

- **Ph.D in Economics**, *Utrecht University*, expected 2029
- **Research Master (M.Sc.) in Multidisciplinary Economics**, *Utrecht University*, 2025  
  *Bright Minds Fellowship Recipient*
- **Bachelor of Arts in Quantitative Economics & Econometrics, and Human Development**, *Connecticut College* (with Certificate in Community Action and Public Policy), 2023

---

<a name="experience"></a>
<h1 id="experience">Teaching & Experience</h1>

## Teaching

### University
- **2026** – First Supervisor, *Economic Policy Thesis (Masters level)*, Utrecht University
- **2026** – Co-Supervisor, *Applied Economics Thesis (Bachelors level)*, Utrecht University
- **2024–2025** – Tutorial Instructor, *Macroeconomics*, Utrecht University
- **2024** – Tutorial Instructor, *Microeconomics, Welfare & Institutions*, Utrecht University
- **2024** – Tutorial Instructor, *Intermediate Microeconomics, Games and Behaviour*, Utrecht University
- **2023** – Teaching Assistant, *Financial Literacy for Life*, Connecticut College

### Schools & Community
- **2021** – Head Teacher, *Mathematics (Primary school)*, Unreasonable Kids College
- **2019–2023** – Teaching Assistant, *Toddler Program (Pre-primary school)*, Connecticut College Preschool
- **2019–2020** – Teaching Assistant, *English as a Second Language (Secondary school)*, New London
- **2019** – Teacher, *English as a Second Language (Adult learning)*, Paper Airplanes: Education for Refugees
- **2019** – Teaching Assistant, *Mathematics (Primary school)*, Schuylerville Central Schools
- **2016–2018** – Teaching Assistant, *STEM (Primary school)*, Camp Invention

---

## Conference Presentations

- **2026** – Dutch Development Economics PhD Workshop, Amsterdam
- **2026** – ISEO Institute, Iseo, Italy
- **2026** – KVS New Paper Series, The Hague
- **2026** – Leuven Economics of Education Research, Leuven
- **2026** – Lisbon Economics and Statistics of Education, Lisbon
- **2025** – Reaching New Heights in Early Childhood Research, Utrecht
- **2024, 2025** – Eastern Economic Association, Boston
- **2023** – Promoting Inclusion in Economic Research, Williams College

---

## Funding & Grants

- **2026** – Dynamic of Youth Early Childhood Funding, Utrecht University
- **2026** – Utrecht University School of Economics Research Institute

---

## Community Engagement

### Migration and Refugees
- **2023** – Participant, *United States Dept. of Education: Refugees & Migration Seminar*, Amman, Jordan
- **2022** – Intern, *Icelandic Human Rights Centre*, Reykjavik
- **2022** – Volunteer, *Danish Refugee Council*, Copenhagen

### Homelessness and Youth Development
- **2023–2024** – Intern, *Center for Housing Equity and Opportunity*, Eastern Connecticut
- **2021** – Intern, *Southeastern Connecticut Community Land Trust*, New London
- **2021** – Intern, *Elks Club Food Pantry*, New London
- **2020** – Intern, *New London Homeless Hospitality Center*, New London
- **2017–2019** – Mentor, *Project LIFT*, Saratoga Springs

### Academic & Leadership
- **2025–2027** – PhD Representative, *Utrecht School of Economics*
- **2023–2025** – Student Assistant, *Center for Global Challenges*, Utrecht University
- **2022–2023** – Chair, *Economics Student Advisory Board*, Connecticut College
- **2021–2023** – Chair, *Human Development Student Advisory Board*, Connecticut College
- **2022–2023** – Office Assistant, *Human Development Department*, Connecticut College
- **2021** – Fellow, *PPIA Public Service Weekend*, Carnegie Mellon University

<a href="#" class="back-to-top">↑ Back to Top</a>

<div class="site-footer">
  <a href="mailto:a.f.brown@uu.nl">a.f.brown@uu.nl</a> &nbsp;·&nbsp;
  Utrecht University, School of Economics &nbsp;·&nbsp;
  Last updated December 2026
</div>
