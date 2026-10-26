# CTL Activity — Award Records (cleaned)

Paste-ready field values for each CtlActivity award record.

* **Title / urlMapPattern:** paste as plain text.
* **longDescription:** open the WYSIWYG editor's source-code view (`<>`), select all, and paste the HTML block over the existing content.
* **Other field fixes:** listed under each record where needed.

Conventions used throughout:

* **Title:** `{Award Name} ({Semester} {YYYY})` — one record per award cycle. The semester/year is the term of the cycle's application/nomination deadline. The `(Semester YYYY)` suffix is also what the Past Recipients page reads the year from.
* **urlMapPattern:** `award-{award-slug}-{semester}-{yyyy}`, lowercase, hyphens only.
* **Award slugs:** `robert-fine-endowment`, `excellence-teaching` (combined), `excellence-teaching-tenure`, `excellence-teaching-nontenure`, `rozanne-brooks-internationalized`, `rozanne-brooks-dedicated-teacher`.
* **Body:** section headings are `<h3>`. No links in the body — links go in `registerApplyLink` / `submissionLink`. Any "this link" reference to a form from a past cycle is marked *(link no longer available)*.
* **oppAmountPaid:** `$` plus comma format (e.g. `$1,000`).
* **categories:** `ctl-at-fdc,award,paid` (drop `paid` for non-monetary awards).


## 1. Robert Fine Faculty Endowment Award — Spring 2026

`efa271e2991af7d4abc7f51a1dcc6ded`

| Field | Value |
|----|----|
| title | `Robert Fine Faculty Endowment Award (Spring 2026)` |
| urlMapPattern | `award-robert-fine-endowment-spring-2026` |
| categories | `ctl-at-fdc,award` (currently empty) |
| isEvent | uncheck (currently checked — this is an opportunity, not an event) |
| oppAmountPaid | `One-course, one-semester teaching load reduction (non-monetary award)` (moved from oppLaborExpectation) |
| oppLaborExpectation | clear (the text above was in this field) |

```html
<p>Established by Peter Fine to benefit junior untenured faculty members at SUNY Cortland who require additional financial support to improve teaching techniques, enhance the classroom experience, provide student-faculty interactions beyond the classroom, or support research and publication efforts, with preference given those activities that involve undergraduate students. The fund is also intended to recognize in perpetuity the generosity of former Cortland student Peter Fine, and his subsequent academic and career accomplishments, particularly in providing affordable housing for New Yorkers. The fund is named in honor of the donor’s father.</p>
<p>The Robert Fine Faculty Endowment Award supports pre-tenure, tenure-track faculty by allowing for a one-course, one semester reduction in teaching load. The award is funded by the Robert and Bette Fine Faculty Development Fund, established in 2003 by Dr. Peter Fine. Applicants for this award must complete one year of teaching at SUNY Cortland before applying.</p>
<p>The Robert Fine Faculty Endowment Award is a competitive award that allows for a decrease in course load to accommodate the pursuit of superior teaching practices, methods or techniques for use in the classroom. Application materials for the following academic year this spring is Tuesday, March 24, 2026.</p>
```


## 2. Excellence in Teaching Award — Fall 2026

`12655b6c3839ba1df97f89ba406b55d4`

| Field | Value |
|----|----|
| title | `Excellence in Teaching Award (Fall 2026)` |
| urlMapPattern | `award-excellence-teaching-fall-2026` |

```html
<p>The Excellence in Teaching Awards at SUNY Cortland are designed to recognize and reward outstanding teaching performance. Unlike other campus awards, this honor focuses solely on exceptional classroom performance, where nominees must demonstrate mastery of teaching techniques and adapt their instructional approach to meet the diverse needs and interests of students. The award highlights the importance of flexibility and innovation in teaching. The recipient will receive a $1,000 honorarium and will be recognized at the annual Teaching-Research-Service Awards ceremony in the following December.</p>
<h3>Eligibility</h3>
<ul>
<li>Eligibility is open to one tenure-track and one non-tenure-track faculty member each year, teaching at the graduate or undergraduate level.</li>
<li>Nominees must have completed at least four semesters of teaching at SUNY Cortland prior to the year of nomination.</li>
<li>There will be a one-year waiting period before a nominee who did not receive the award may be nominated again.</li>
<li>Self-nominations are not accepted.</li>
</ul>
<h3>Criteria for Selection</h3>
<p>The sole criterion for the <em>Excellence in Teaching Award</em> is skill in teaching. In the selection of persons for this award, the following criteria will be considered:</p>
<ul>
<li>There must be positive evidence that the nominee performs superbly in the classroom.</li>
<li>The nominee must maintain a flexible instructional style that readily adapts to students' needs, interests, and problems.</li>
<li>Nominees must set high standards for students and help them attain academic excellence.</li>
<li>Nominees must work actively with individual students to help them improve their scholarly and/or artistic performance.</li>
<li>Consideration will be given based on the number of students per course, and different teaching techniques employed in various courses as well as the quality, quantity, and difficulty of the tasks or work assigned to students.</li>
<li>The Faculty Development Committee uses a Teaching Observation Report to evaluate nominees.</li>
</ul>
<h3>Selection Process</h3>
<p>Nominations for this award can arise from faculty, students, or administration based on continuing and recognized teaching quality. Names of potential candidates will be sought through a campus-wide email announcement.</p>
<ol>
<li>FDC members will make classroom observations once during the fall semester and once during the spring semester at the convenience of the nominee. Note: It is the nominee's responsibility to communicate with their observer about dates/times not relevant for observations and/or identify best times for observations during their teaching schedule for fall and spring.</li>
<li>The committee will complete deliberations in late spring, and all nominees will be notified of the outcome immediately.</li>
</ol>
<h3>Documentation Required of Candidates</h3>
<p><strong>Nominees will not be considered unless all documentation is provided to the Faculty Development Committee in the approved form by the deadline.</strong></p>
<p>Candidates who accept their nomination are asked to provide the following supporting evidence by <strong>March 10,</strong> or the following business day if the due date should fall on a weekend.</p>
<ol>
<li>Syllabi for all courses taught in the current academic year (fall/spring).</li>
<li>Statement of Teaching Philosophy of no more than two pages.</li>
<li>Supporting evidence that documents the effectiveness of teaching techniques. Evidence can include, but is not limited to: teaching materials; student work and/or evaluations that target the specific category for which the nomination has been made; and/or students’ statements on how the nominee’s work in the targeted category has enhanced their learning.</li>
<li>A minimum of two years' course teaching evaluations (CTEs) from the candidate's most recent teaching assignments.</li>
<li>A letter of support from <strong><em>either</em></strong> the appropriate Chair or Dean.</li>
</ol>
```


## 3. Excellence in Teaching Award — Tenure Track — Spring 2025

`e5c7fc217982a8cfc0c8104b816d4f83`

| Field | Value |
|----|----|
| title | `Excellence in Teaching Award — Tenure Track (Spring 2025)` |
| urlMapPattern | `award-excellence-teaching-tenure-spring-2025` |
| categories | `ctl-at-fdc,award,paid` (currently `award`) |
| oppAmountPaid | `$1,000` (currently `1000`) |
| signupDeadline | check — currently `06/30/2026`, which doesn't match a 2025 cycle |

```html
<p>The Tenure Track Excellence in Teaching Award at SUNY Cortland is designed to recognize and reward outstanding teaching performance. Unlike other campus awards, this honor focuses solely on exceptional classroom performance, where nominees must demonstrate mastery of teaching techniques and adapt their instructional approach to meet the diverse needs and interests of students. The award highlights the importance of flexibility and innovation in teaching. The recipient will receive a $1,000 honorarium, and will be recognized at the annual Teaching-Research-Service Awards ceremony.</p>
<h3>Eligibility</h3>
<p>Eligibility is open to tenure track faculty, teaching at the graduate or undergraduate level, who have completed at least four semesters of teaching at SUNY Cortland prior to the year of nomination.</p>
<h3>How to Nominate</h3>
<p>Use this link, Excellence in Teaching Nomination Form (Adobe Online) <em>(link no longer available)</em> to complete the required information regarding the nominee along with the attachment of your letter of nomination by the due date. Your nomination will automatically be routed to the Faculty Development Center (FDC). The FDC will notify the nominated faculty member directly after the deadline date.</p>
```


## 4. Excellence in Teaching Award — Non-Tenure Track — Spring 2025

`eff42cfb916f1386023d4025d43e322a`

| Field | Value |
|----|----|
| title | `Excellence in Teaching Award — Non-Tenure Track (Spring 2025)` (no change) |
| urlMapPattern | `award-excellence-teaching-nontenure-spring-2025` |
| categories | `ctl-at-fdc,award,paid` (currently `award`) |
| oppAmountPaid | `$1,000` (currently `1000`) |
| signupDeadline | check — currently `06/30/2026`, which doesn't match a Spring 2025 cycle |

```html
<p>The Non-Tenure Track Excellence In Teaching Award at SUNY Cortland is designed to recognize and reward outstanding teaching performance. Unlike other campus awards, this honor focuses solely on exceptional classroom performance, where nominees must demonstrate mastery of teaching techniques and adapt their instructional approach to meet the diverse needs and interests of students. The award highlights the importance of flexibility and innovation in teaching. The recipient will receive a $1,000 honorarium, and will be recognized at the annual Teaching-Research-Service Awards ceremony.</p>
<h3>Eligibility</h3>
<p>Eligibility is open to non-tenure track faculty, teaching at the graduate or undergraduate level, who have completed at least four semesters of teaching at SUNY Cortland prior to the year of nomination.</p>
<h3>How to Nominate</h3>
<p>Use this link, Excellence in Teaching Nomination Form (Adobe Online) <em>(link no longer available)</em> to complete the required information regarding your nominee along with the attachment of your letter of nomination by the due date. Your nomination when submitted will automatically be routed to the Faculty Development Center (FDC). The FDC will notify the nominated faculty member directly after the deadline date.</p>
```


## 5. Rozanne M. Brooks Internationalized Curricular Development Award — Fall 2026

`b8e21a76fa72eb898f2af4757f6a3cef`

| Field | Value |
|----|----|
| title | `Rozanne M. Brooks Internationalized Curricular Development Award (Fall 2026)` |
| urlMapPattern | `award-rozanne-brooks-internationalized-fall-2026` |
| primaryContact | `fdc@cortland.edu` (currently empty; every other award uses this) |

```html
<p>Rozanne M. Brooks was a member of the Sociology/Anthropology Department from 1956 until 1992. During her tenure, she was named a Distinguished Teaching Professor, and she dedicated her career to effective teaching. She was also an international traveler of excellence, and she used her travel experiences to bolster her course content on a regular basis. This award recognizes two of Rozanne’s most ardent passions: teaching and international travel, resulting in the effective combining of the two.</p>
<p>The Rozanne M. Brooks Internationalized Curricular Development Award (ICDA) supports curricular development of a new (semester-long) course that contains a significant international curricular component. Development of the component must entail international travel (during summer, or sabbatical semester/year). The award, in the amount of $4000, is intended to partially or wholly defray the costs of international travel associated with the course content development.</p>
<h3>Eligibility</h3>
<p>Eligibility is open to tenured and untenured tenure-track faculty (carrying a full-time teaching load) at the undergraduate level who have completed at least eight semesters (four academic years) of teaching at SUNY Cortland prior to the year of application. There will be a one-year waiting period before a candidate may apply again.</p>
<p>Applications are not considered officially submitted until all required documentation and signatures have been received. Any application that is incomplete, missing signatures, or lacks the necessary documentation by the deadline will not be considered for review. After your chair and dean review your application, you will receive a confirmation email indicating your application has been filed. Please allow adequate time for your department chair and dean to review the Adobe online application to meet the published deadline.</p>
<h3>Criteria for Selection</h3>
<p>The Faculty Development Committee (FDC) serves as the peer review body for this award. In making determinations regarding the award, the committee evaluates applications based on the following criteria, listed in order of importance:</p>
<ol>
<li>The successful candidate will exhibit the qualities intrinsic to the career of Rozanne Brooks. The awardee will be a faculty member whose commitment to students and to academic excellence, as well as dedication to ensuring the study of internationalism, is clearly represented in the award’s application.</li>
<li>The successful candidate will provide clarity in the application materials regarding travel, course development, and curricular integration.</li>
<li>The successful application will be prioritized for funding in the following (descending) order:
<ol>
<li>A faculty member whose current course offerings do not have international content and whose prior research and teaching have not been international in nature.</li>
<li>A faculty member who may have international content and research/teaching backgrounds in one international region but now wishes to launch a research/teaching agenda in a new area (e.g., someone whose research/courses have all focused on Italy may apply to develop a course on Spain).</li>
<li>A faculty member who wishes to develop a new course topic on an international region with which they are already familiar (e.g., someone who teaches on Japanese politics wishes to develop a course on Japanese art).</li>
</ol>
</li>
</ol>
<h3>Documentation Required of Candidates</h3>
<ol>
<li>The candidate must provide the following documentation that demonstrates dedication, effectiveness, and teaching on the Cortland campus.
<ol>
<li>CV that includes all courses taught at SUNY Cortland and elsewhere (5 pages maximum)</li>
<li>A full set of CTEs for the two years of courses taught at SUNY Cortland prior to application.</li>
<li>Three letters of support from students</li>
</ol>
</li>
<li>The candidate must submit a statement (no more than 1250 words) explaining the following four items:
<ol>
<li>Provides a description of the new course to be developed (topics, themes, etc.).</li>
<li>Lists the international area(s) that require visits in order to develop the course and why visits are necessary.</li>
<li>Shows why the applicant is the ideal person to develop this course.</li>
<li>Provides details for how the course will contribute to the internationalization of the faculty member’s and department’s curricular efforts.</li>
</ol>
</li>
<li>Provide a description of how the new course will fit into academic majors/minors in the applicant’s department, and if relevant, how it might contribute to the university’s curricular offerings (e.g., General Education, other departments’ majors/minors, etc.) (no more than 250 words).</li>
<li>Provide details on whether the new course content overlaps in any way with existing courses in SUNY Cortland’s curricular offerings; the applicant should describe how the new course will differ from these (no more than 100 words)</li>
<li>Provide a letter from the applicant’s department chair acknowledging the faculty member’s intent to develop the course and offering support for its eventual insertion into the department’s majors/minors.</li>
<li>Include a draft of the course syllabus.</li>
<li>Include a budget projection of all costs associated with international travel and projected dates of travel.</li>
</ol>
<h3>Post-Award Documentation Required</h3>
<ol>
<li>Within six months of completion of award travel, the awardee must submit a report (no more than 2000 words) describing their international travel and experiences (supported by this award) and how these contributed to course development.</li>
<li>Within six months of completion of award travel, awardee must submit a curricular package to the curricular stream proposing the new course for inclusion in the awardee’s majors/minors programs and/or SUNY Cortland’s other curricular offerings (e.g., the General Education program).</li>
</ol>
```


## 6. Rozanne M. Brooks Internationalized Curricular Development Award — Fall 2025

`3186b982e586667c0d944f9e8808ece0`

| Field | Value |
|----|----|
| title | `Rozanne M. Brooks Internationalized Curricular Development Award (Fall 2025)` (no change) |
| urlMapPattern | `award-rozanne-brooks-internationalized-fall-2025` |
| categories | `ctl-at-fdc,award,paid` (currently `award`) |
| oppAmountPaid | `$4,000` (currently `4000`) |

```html
<h3>Description</h3>
<p>Rozanne M. Brooks was a member of the Sociology/Anthropology Department from 1956 until 1992. During her tenure she was named a Distinguished Teaching Professor, and she dedicated her career to effective teaching. She was also an international traveler of excellence, and she used her travel experiences to bolster her course content on a regular basis. This award recognizes two of Rozanne’s most ardent passions: teaching and international travel, resulting in the effective combining of the two.</p>
<p>The Rozanne M. Brooks Internationalized Curricular Development Award (ICDA) supports curricular development of a new (semester-long) course that contains a significant international curricular component. Development of the component must entail international travel (during summer, or sabbatical semester/year). The award, in the amount of $4000, is intended to partially or wholly defray the costs of international travel associated with the course content development.</p>
<p>Application materials are due Oct. 20.</p>
<h3>Eligibility</h3>
<p>Eligibility is open to tenured and untenured tenure-track faculty (carrying a full-time teaching load) at the undergraduate level who have completed at least eight semesters (four academic years) of teaching at SUNY Cortland prior to the year of application. There will be a one-year waiting period before a candidate may apply again.</p>
<p>Please use this link, Rozanne M. Brooks ICDA Application Form (Adobe) <em>(link no longer available)</em> to complete your application. The online application and required attachments must be submitted by the Oct. 20 due date.</p>
<p>The online application will require you to complete your department chair and dean's names/email address and will automatically route your application to them. After review/approval by both the department chair (or supervisor), and the appropriate dean (or vice-president), the application will automatically be routed to the Faculty Development Center for the committee's review.</p>
<p>Applications are not considered officially submitted until all required documentation and signatures have been received. Any application that is incomplete, missing signatures, or lacks the necessary documentation by the deadline will not be considered for review. After your chair and dean review your application, you will receive a confirmation email indicating your application has been filed. Please allow adequate time for your department chair and dean to review the adobe online application to meet the published deadline.</p>
<p>Questions or additional information regarding this process can be directed to the Faculty Development Center via email.</p>
<h3>Criteria for Selection</h3>
<p>The Faculty Development Center (FDC) Committee serves as the peer review body for this award. In making determinations regarding the award, the committee evaluates applications based on the following criteria, listed in order of importance:</p>
<ol>
<li>The successful candidate will exhibit the qualities intrinsic to the career of Rozanne Brooks. The awardee will be a faculty member whose commitment to students and to academic excellence, as well as dedication to ensuring the study of internationalism, is clearly represented in the award’s application.</li>
<li>The successful candidate will provide clarity of the application materials regarding travel, course development, and curricular integration.</li>
<li>The successful application will be prioritized for funding in the following (descending) order:
<ol>
<li>A faculty member whose current course offerings do not have international content and whose prior research and teaching have not been international in nature.</li>
<li>A faculty member who may have international content and research/teaching backgrounds in one international region but now wish to launch a research/teaching agenda in a new area (e.g., someone whose research/courses have all focused on Italy may apply to develop a course on Spain).</li>
<li>A faculty member who wishes to develop a new course topic on an international region with which they are already familiar (e.g., someone who teaches on Japanese politics wishes to develop a course on Japanese art).</li>
</ol>
</li>
</ol>
<h3>Selection Process</h3>
<p>Applications for potential candidates for the Internationalized Curricular Development award will be sought through a campus-wide email announcement. Applications should be submitted through this link, Rozanne M. Brooks ICDA Application Form (Adobe) <em>(link no longer available)</em> by the Oct 20, due date. Reminder, applications with attached supporting materials are automatically routed to your chair, dean for required approvals for review by the committee.</p>
<p>The committee will complete its deliberations in late November, and applicants will be notified of the outcome immediately.</p>
<h3>Documentation Required of Candidates</h3>
<p>A completed Rozanne M. Brooks ICDA Application Form (Adobe) requires attachment of the following supporting documents:</p>
<ul>
<li>The candidate must provide the following documentation that demonstrates dedication, effectiveness, and teaching on the Cortland campus.
<ul>
<li>CV that includes all courses taught at SUNY Cortland and elsewhere (5 pages maximum)</li>
<li>A full set of CTEs for the two years of courses taught at SUNY Cortland prior to application.</li>
<li>Three letters of support from students</li>
</ul>
</li>
<li>The candidate must submit a statement (no more than 1250 words) explaining the following four items:
<ol>
<li>Provides a description of the new course to be developed (topics, themes, etc.).</li>
<li>Lists the international area(s) that require visits in order to develop the course and why visits are necessary.</li>
<li>Shows why the applicant is the ideal person to develop this course.</li>
<li>Provides details for how the course will contribute to the internationalization of the faculty member’s and department’s curricular efforts.</li>
</ol>
</li>
<li>Provide a description of how the new course will fit into academic majors/minors in the applicant’s department, and if relevant, how it might contribute to the university’s curricular offerings (e.g., General Education, other departments’ majors/minors, etc.) (no more than 250 words).</li>
<li>Provide details for whether the new course content overlaps in any way with existing courses in SUNY Cortland’s curricular offerings, the applicant should describe how the new course will differ from these (no more than 100 words)</li>
<li>Provide a letter from applicant’s department chair acknowledging the faculty member’s intent to develop the course and offering support for its eventual insertion into department’s majors/minors.</li>
<li>Include a draft of the course syllabus.</li>
<li>Include a budget projection of all costs associated with international travel and projected dates of travel.</li>
</ul>
<h3>Post-Award Documentation Required</h3>
<ul>
<li>Within six months of completion of award travel, awardee must submit a report (no more than 2000 words) describing their international travel and experiences (supported by this award) and how these contributed to course development.</li>
<li>Within six months of completion of award travel, awardee must submit a curricular package to the curricular stream proposing the new course for inclusion in the awardee’s majors/minors programs and/or SUNY Cortland’s other curricular offerings (e.g., the General Education program).</li>
</ul>
<h3>Dispensation of Award Funds</h3>
<p>Reimbursement for costs incurred prior to travel (e.g., airfare, hotel) will be provided. The awardee will provide all receipts for reimbursement, up to the amount of the award itself, to the Faculty Development Office, Brockway Hall, Room 215L.</p>
```


## 7. Rozanne M. Brooks Dedicated Teacher's Award — Fall 2026

`45207f38fd48bf954995e8cae4a3b9ed`

| Field | Value |
|----|----|
| title | `Rozanne M. Brooks Dedicated Teacher's Award (Fall 2026)` |
| urlMapPattern | `award-rozanne-brooks-dedicated-teacher-fall-2026` |

```html
<p>The Rozanne M. Brooks Dedicated Teacher's Award is presented to individuals who are outstanding teachers in the classroom, who spend considerable time with students and are very student oriented. These teachers are also active and worthwhile participants in the business of the College and involved with curriculum.</p>
<p>This award was made possible by Rozanne Brooks, a Distinguished Teaching Professor and founding chair of the Sociology Department. She was a dynamic force on the SUNY Cortland campus for many years. Prior to her death in 1997 she set aside funds to help establish a special annual award to be presented to a SUNY Cortland Professor. Funding continues to come from the Brooks estate, her former students, many friends and colleagues who made gifts in her memory.</p>
<p>The College's Rozanne Brooks Dedicated Teachers Award Committee chooses one recipient each year to receive the $7,500 award. It can be used for, in Brooks' words, "for experimentation, purchase of books and special materials, travel or to do whatever they want to do that they think might enhance their ability to teach".</p>
<h3>Nominations and Eligibility</h3>
<p>The Award Committee seeks nominations from the current faculty. Self-nominations are disallowed. The award is open to full-time teaching faculty who possess continuing appointment and have been employed at SUNY Cortland for a minimum of five years. Nomination shall follow the same criteria as the Distinguished Teaching Professorship and the Chancellor's Awards for Excellence in Teaching with the exception of the publication expectation.</p>
<h3>Selection Process</h3>
<p>The selection process includes observation of classes and preparation of a brief but appropriate dossier. This dossier should include the name of the nominating professor and a one- or two-paragraph statement summarizing the pertinent attributes of the candidate.</p>
<h3>The Rozanne M. Brooks Dedicated Teacher's Award Committee for 2026-2027</h3>
<ul>
<li>Matt Madden, Ph.D.: (Interim Chair) School of Professional Studies</li>
<li>Kathleen Lawrence, Ph.D.: (Member) School of Arts and Sciences</li>
<li>Lin Lin, Ph.D.: (Member) School of Education</li>
</ul>
```


## 8. Rozanne M. Brooks Dedicated Teacher's Award — Fall 2024

`e5cb79117bcc6b3b0f3e6d40ac190a85`

| Field | Value |
|----|----|
| title | `Rozanne M. Brooks Dedicated Teacher's Award (Fall 2024)` (currently "Teacher Award") |
| urlMapPattern | `award-rozanne-brooks-dedicated-teacher-fall-2024` (no change) |
| categories | `ctl-at-fdc,award,paid` (currently `award`) |
| oppAmountPaid | `$7,500` (currently `7500`) |

```html
<p>For a number of years before her death in 1997, Rozanne M. Brooks set aside funds to help establish a special annual award to be presented to a SUNY Cortland professor.</p>
<p>"One of the things that's bothered me over the years is that very often in academe, everybody talks about publishing, publishing, publishing," explained Brooks at the time, "Well, that's all very nice and those people are very often rewarded with merit increases and promotions. But a professor who's sitting home at a computer writing a book is not doing a damn thing for his or her students.</p>
<p>"Those individuals who are really dedicated teachers, who spend lots of hours in their office talking to kids, who go to all the events on campus, who do the committee work, who are really a force on the faculty and within the academic community, are the people not rewarded enough. It is my intention with this fund to do something about that."</p>
<p>The Rozanne M. Brooks Dedicated Teacher's Award was created and is presented to individuals who are outstanding teachers in the classroom, who spend considerable time with students and are very student oriented. These teachers are also active and worthwhile participants in the business of the College and involved with curriculum.</p>
<p>The award is funded by the Brooks estate, her former students, many friends and colleagues who made gifts in her memory. The recipient is chosen by the College's Brooks Dedicated Teachers Award Committee and can use the $7,500 award, in Brooks' words, "for experimentation, purchase of books and special materials, travel or to do whatever they want to do that they think might enhance their ability to teach"</p>
<h3>Nominations and Eligibility</h3>
<p>The Award Committee seeks nominations from the current faculty. Self-recommendations are disallowed. The award is open to full-time teaching faculty who possess continuing appointment and have been employed at SUNY Cortland for a minimum of five years. Nomination shall follow the same criteria as the Distinguished Teaching Professorship and the Chancellor's Awards for Excellence in Teaching with the exception of the publication expectation.</p>
<h3>Selection Process</h3>
<p>The selection process includes observation of classes and preparation of a brief but appropriate dossier. This dossier should include the name of the nominating professor and a one- or two-paragraph statement summarizing the pertinent attributes of the candidate.</p>
```


