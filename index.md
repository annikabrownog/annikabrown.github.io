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

  /* ── Contact line ── */
  .contact-line {
    margin-top: 28px;
    margin-bottom: 8px;
    font-size: 1rem;
    color: #555;
    text-align: center;
    letter-spacing: 0.03em;
  }

  .contact-line a {
    color: #555;
    text-decoration: none;
    border-bottom: 1px solid #ddd;
  }

  .contact-line a:hover { color: #007bff; border-color: #007bff; }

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

  /* ── Tags ── */
  .tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 20px;
  }

  .tag {
    font-size: 0.82rem;
    font-weight: 500;
    color: #555;
    background: #f0f4f8;
    padding: 4px 10px;
    border-radius: 20px;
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

  /* ── CV Table Sections ── */
  .cv-section {
    margin-bottom: 2.5rem;
  }

  .cv-entry {
    display: grid;
    grid-template-columns: 90px 1fr;
    gap: 0 20px;
    margin-bottom: 1rem;
    font-size: 0.97rem;
    line-height: 1.5;
  }

  .cv-year {
    color: #999;
    font-size: 0.88rem;
    padding-top: 2px;
    white-space: nowrap;
  }

  .cv-body strong {
    color: #222;
    font-weight: 600;
  }

  .cv-body .cv-where {
    color: #666;
    font-style: italic;
  }

  .cv-body .cv-note {
    display: block;
    margin-top: 4px;
    font-size: 0.9rem;
    color: #666;
    line-height: 1.5;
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
  <a href="#cv">Education</a>
  <a href="#experience">Teaching & Engagement</a>
</div>

<h1 style="text-align:center; font-size:2rem; font-weight:700; margin-top:32px; margin-bottom:4px; border:none; padding:0;">Annika Brown Steinharter</h1>

<p class="contact-line">
  <a href="mailto:a.f.brown@uu.nl">a.f.brown@uu.nl</a> &nbsp;·&nbsp;
  <a href="assets/Annika_Brown_CV.pdf">Curriculum Vitae</a>
</p>

---

<a name="about"></a>
<h1 id="about">About Me</h1>

<div class="about-container">
  <div class="about-text">
    My research sits at the intersection of education, development, and policy. I study early childhood programs: who gains access, how program design shapes outcomes, and what expansions mean for the children already inside the system. My current work uses randomized trials and linked administrative data to ask questions that standard evaluations miss — not just whether a program works for those who enter, but what it does to those already enrolled, and whether the tools we use to measure child development are giving us the right answers. I am also interested in how early investments interact with family resources and labor market decisions, and in migration and refugee integration.

    <br><br>

    I came to these questions through years of on-the-ground work before I started studying them. I mentored elementary school students in an after-school program for at-risk youth, taught ESL to adult refugees, worked in a toddler classroom for four years, staffed a homeless helpline, ran food distribution for hundreds of families, and spent time in Copenhagen and Reykjavik working directly with refugee organizations. That work shaped what I study and how I think about it.

    <br><br>

    Outside of research, you will find me outside.

    <div class="tags">
      <span class="tag">Applied Microeconomics</span>
      <span class="tag">Economics of Education</span>
      <span class="tag">Development Economics</span>
      <span class="tag">Labor Economics</span>
      <span class="tag">Randomized Controlled Trials</span>
      <span class="tag">Difference-in-Differences</span>
      <span class="tag">Psychometric Methods</span>
      <span class="tag">CBS Microdata</span>
      <span class="tag">Linked Administrative Data</span>
    </div>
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
      Empirical economists often treat test scores as observed outcomes, although these measures are constructed from item responses under explicit psychometric assumptions. This paper examines how those assumptions shape policy-relevant inference in education experiments. Using item-level data from a randomized preschool-access intervention in Bulgaria, I compare Classical Test Theory (CTT) and Item Response Theory (IRT) scores constructed from identical responses across five developmental domains. At the mean, conclusions are stable: CTT and IRT scores are highly correlated and yield statistically similar intent-to-treat effects. In the tails, however, differences are substantively important. Relative to CTT, IRT produces greater dispersion, generating non-trivial re-ranking, disagreement in at-risk classification, and subgroup treatment-effect differences concentrated among minority children and children not enrolled at baseline. The policy implication is direct: average effects may appear robust while targeting conclusions are not. Sensitivity to scoring rules should be reported routinely as part of transparent policy analysis.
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
      This project studies how childcare subsidies (<em>kinderopvangtoeslag</em>) in the Netherlands affect parents' childcare decisions, parental employment, and children's later school performance. Over the past two decades, the Dutch government has repeatedly changed childcare subsidies, altering affordability across family types. We use these policy changes combined with linked administrative data on childcare use, subsidies, parental income, and school test scores from grade 1 to identify causal effects on childcare take-up, parental employment, and primary school outcomes. The findings will inform how childcare subsidies support parental employment and child development, and whether the funding system contributes to more equal opportunities across socioeconomic backgrounds.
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
  <div class="paper-authors">2021–2022, Aarhus University and Connecticut College, Independent Study</div>
  <div class="paper-abstract">Observed and analyzed prosocial behaviors in toddlers across cultural contexts, with a focus on socioeconomic status.</div>
</div>

<div class="paper">
  <div class="paper-title">Financial Inclusion of the Underprivileged: Mobile Money</div>
  <div class="paper-authors">2021, Research Assistant with Purba Mukerji (Connecticut College)</div>
  <div class="paper-abstract">Data collection on mobile money usage and its effects on financial inclusion for low-income communities.</div>
</div>

<a href="#" class="back-to-top">↑ Back to Top</a>

---

<a name="cv"></a>
<h1 id="cv">Education</h1>

<div class="cv-section">
  <div class="cv-entry">
    <div class="cv-year">2025–2029</div>
    <div class="cv-body">
      <strong>Ph.D. in Economics</strong>
      <span class="cv-where">, Utrecht University, Netherlands</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2023–2025</div>
    <div class="cv-body">
      <strong>Research Master (M.Sc.) in Multidisciplinary Economics</strong>
      <span class="cv-where">, Utrecht University, Netherlands</span>
      <span class="cv-note">Bright Minds Fellowship Recipient</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2019–2023</div>
    <div class="cv-body">
      <strong>B.A. in Quantitative Economics and Econometrics, and Human Development</strong>
      <span class="cv-where">, Connecticut College, USA</span>
      <span class="cv-note">Certificate in Community Action and Public Policy. Exchange semester, Copenhagen, Denmark (2022).</span>
    </div>
  </div>
</div>

---

<a name="experience"></a>
<h1 id="experience">Teaching & Experience</h1>

## Teaching

<p style="color:#555; line-height:1.75; margin-bottom:28px;">I genuinely like being in the classroom. The challenge of making something digestible and engaging is different every time — adult refugees learning English, six-year-olds in math class, and first-year bachelor students all require completely different approaches — and that is what makes it fun. I am drawn to the moments when something clicks for someone, and I like being the person who helped get them there.</p>

<h3 style="color:#555; font-weight:600; margin-top:28px;">University</h3>

<div class="cv-section">
  <div class="cv-entry">
    <div class="cv-year">2026</div>
    <div class="cv-body">
      <strong>First Supervisor</strong>, Economic Policy Thesis (Masters level)
      <span class="cv-where">, Utrecht University</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2026</div>
    <div class="cv-body">
      <strong>Co-Supervisor</strong>, Applied Economics Thesis (Bachelors level)
      <span class="cv-where">, Utrecht University</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2024–2025</div>
    <div class="cv-body">
      <strong>Tutorial Instructor</strong>, Macroeconomics
      <span class="cv-where">, Utrecht University</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2024</div>
    <div class="cv-body">
      <strong>Tutorial Instructor</strong>, Microeconomics, Welfare and Institutions
      <span class="cv-where">, Utrecht University</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2024</div>
    <div class="cv-body">
      <strong>Tutorial Instructor</strong>, Intermediate Microeconomics, Games and Behaviour
      <span class="cv-where">, Utrecht University</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2023</div>
    <div class="cv-body">
      <strong>Teaching Assistant</strong>, Financial Literacy for Life
      <span class="cv-where">, Connecticut College</span>
    </div>
  </div>
</div>

<h3 style="color:#555; font-weight:600; margin-top:28px;">Schools and Community</h3>

<div class="cv-section">
  <div class="cv-entry">
    <div class="cv-year">2021</div>
    <div class="cv-body">
      <strong>Head Teacher</strong>, Mathematics (Primary school)
      <span class="cv-where">, Unreasonable Kids College</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2019–2023</div>
    <div class="cv-body">
      <strong>Teaching Assistant</strong>, Toddler Program (Pre-primary school)
      <span class="cv-where">, Connecticut College Preschool</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2019–2020</div>
    <div class="cv-body">
      <strong>Teaching Assistant</strong>, English as a Second Language (Secondary school)
      <span class="cv-where">, New London</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2019</div>
    <div class="cv-body">
      <strong>Teacher</strong>, English as a Second Language (Adult learning)
      <span class="cv-where">, Paper Airplanes: Education for Refugees</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2019</div>
    <div class="cv-body">
      <strong>Teaching Assistant</strong>, Mathematics (Primary school)
      <span class="cv-where">, Schuylerville Central Schools</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2016–2018</div>
    <div class="cv-body">
      <strong>Teaching Assistant</strong>, STEM (Primary school)
      <span class="cv-where">, Camp Invention</span>
    </div>
  </div>
</div>

---

## Conferences

<div class="cv-section">
  <div class="cv-entry">
    <div class="cv-year">2026</div>
    <div class="cv-body">Dutch Development Economics PhD Workshop, Amsterdam</div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2026</div>
    <div class="cv-body">ISEO Institute, Iseo, Italy</div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2026</div>
    <div class="cv-body">KVS New Paper Series, The Hague</div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2026</div>
    <div class="cv-body">Leuven Economics of Education Research, Leuven</div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2026</div>
    <div class="cv-body">Lisbon Economics and Statistics of Education, Lisbon</div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2025</div>
    <div class="cv-body">Reaching New Heights in Early Childhood Research, Utrecht</div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2024–2025</div>
    <div class="cv-body">Eastern Economic Association, Boston</div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2023</div>
    <div class="cv-body">Promoting Inclusion in Economic Research, Williams College</div>
  </div>
</div>

---

## Funding and Grants

<div class="cv-section">
  <div class="cv-entry">
    <div class="cv-year">2026</div>
    <div class="cv-body">
      <strong>Dynamics of Youth Early Childhood Funding</strong>
      <span class="cv-where">, Utrecht University</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2026</div>
    <div class="cv-body">
      <strong>Utrecht University School of Economics Research Institute</strong>
    </div>
  </div>
</div>

---

## Volunteering

<p style="color:#555; line-height:1.75; margin-bottom:28px;">Long before I was a researcher, I was a volunteer. Starting in high school and running through my undergraduate years, I kept finding my way into programs and organizations working on the same problems I now study. Some of it was planned; a lot of it was just showing up wherever I could be useful.</p>

<div class="cv-section">
  <div class="cv-entry">
    <div class="cv-year">2023–2024</div>
    <div class="cv-body">
      <strong>Volunteer Coordinator</strong>, Stichting Dar al Yasmin
      <span class="cv-where">, Nijmegen, Netherlands</span>
      <span class="cv-note">Coordinated events and workshops for 70+ volunteers working to support newcomers and asylum seekers in the Netherlands.</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2023–2024</div>
    <div class="cv-body">
      <strong>Intern</strong>, Center for Housing Equity and Opportunity
      <span class="cv-where">, Eastern Connecticut</span>
      <span class="cv-note">Conducted housing equity research and mapped local zoning decision-makers.</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2023</div>
    <div class="cv-body">
      <strong>Participant</strong>, U.S. Department of Education: Refugees and Migration Seminar
      <span class="cv-where">, Amman, Jordan</span>
      <span class="cv-note">Competitively selected seminar; visited refugee camps and engaged with NGOs and government officials on the ground.</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2022</div>
    <div class="cv-body">
      <strong>Intern</strong>, Icelandic Human Rights Centre
      <span class="cv-where">, Reykjavik, Iceland</span>
      <span class="cv-note">Developed resources on immigration and asylum processes for people navigating them for the first time; coordinated legal appointments and communications.</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2022</div>
    <div class="cv-body">
      <strong>Volunteer</strong>, Danish Refugee Council
      <span class="cv-where">, Copenhagen, Denmark</span>
      <span class="cv-note">Distributed resources to arriving refugees; organized a computer donation drive; developed adult ESL lessons.</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2021</div>
    <div class="cv-body">
      <strong>Intern</strong>, Southeastern Connecticut Community Land Trust
      <span class="cv-where">, New London, CT</span>
      <span class="cv-note">Researched zoning and segregation; presented findings to promote equitable homeownership.</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2021</div>
    <div class="cv-body">
      <strong>Intern</strong>, Elks Club Food Pantry
      <span class="cv-where">, New London, CT</span>
      <span class="cv-note">Supported food distribution for 200+ families; delivered groceries to homebound residents.</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2020</div>
    <div class="cv-body">
      <strong>Intern</strong>, New London Homeless Hospitality Center
      <span class="cv-where">, New London, CT</span>
      <span class="cv-note">Staffed homeless helpline; managed social media outreach.</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2017–2019</div>
    <div class="cv-body">
      <strong>Mentor</strong>, Project LIFT
      <span class="cv-where">, Saratoga Springs, NY</span>
      <span class="cv-note">Weekly mentoring program for at-risk elementary students. Joined below the minimum volunteer age; kept coming back every week for two years.</span>
    </div>
  </div>
</div>

---

## Leadership

<p style="color:#555; line-height:1.75; margin-bottom:28px;">I grew up quite shy, and what I found — almost by accident — is that having a role or a responsibility made it much easier to find my voice. Leadership positions gave me somewhere to put my energy, and I discovered I genuinely enjoy being someone people can rely on and helping things run well. That has been true whether the role was chairing a student board, representing a PhD cohort, or organizing a cross-disciplinary council from scratch.</p>

<div class="cv-section">
  <div class="cv-entry">
    <div class="cv-year">2025–2027</div>
    <div class="cv-body">
      <strong>PhD Representative</strong>, Utrecht School of Economics
      <span class="cv-note">Coordinates PhD feedback sessions, onboarding for new students, social events, and liaison to the department research institute and faculty.</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2023–2025</div>
    <div class="cv-body">
      <strong>Student Assistant</strong>, Center for Global Challenges, Utrecht University
      <span class="cv-note">Coordinated student events, established a cross-disciplinary student council, and organized programming focused on the Global South.</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2022–2023</div>
    <div class="cv-body">
      <strong>Chair</strong>, Student Advisory Board (Economics and Human Development)
      <span class="cv-where">, Connecticut College</span>
      <span class="cv-note">Liaison between students and faculty in two departments; organized engagement events.</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2021–2023</div>
    <div class="cv-body">
      <strong>Fellow</strong>, Holleran Center for Community Action
      <span class="cv-where">, Connecticut College</span>
      <span class="cv-note">Advised 100+ students in community placements; promoted engagement through outreach and classroom presentations.</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2022–2023</div>
    <div class="cv-body">
      <strong>Office Assistant</strong>, Human Development Department
      <span class="cv-where">, Connecticut College</span>
      <span class="cv-note">Administrative and research support; managed confidential materials.</span>
    </div>
  </div>
  <div class="cv-entry">
    <div class="cv-year">2021</div>
    <div class="cv-body">
      <strong>Fellow</strong>, PPIA Public Service Weekend
      <span class="cv-where">, Carnegie Mellon University</span>
      <span class="cv-note">Competitively selected public service conference; participated in an equity-focused policy hackathon.</span>
    </div>
  </div>
</div>

<a href="#" class="back-to-top">↑ Back to Top</a>

<div class="site-footer">
  <a href="mailto:a.f.brown@uu.nl">a.f.brown@uu.nl</a> &nbsp;·&nbsp;
  Utrecht University, School of Economics &nbsp;·&nbsp;
  Last updated December 2026
</div>
