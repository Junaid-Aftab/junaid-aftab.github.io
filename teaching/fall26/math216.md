---
title: "MATH 214 – Applied Linear Algebra"
layout: page
permalink: /teaching/fall26/math214/
description: "This is the Fall 2026 webpage for the course MATH 214: Applied Linear Algebra."
nav: false
---

### Course Information:

**Instructor:** Junaid Aftab  
**Email:** [junaida@umich.edu](mailto:junaida@umich.edu)   
**Meeting Times:** TuTh: 4:00 PM – 6:00 PM (Section 003) and 6:00 PM – 8:00 PM (Section 004)  
**Location:** 1250 Undergraduate Sciences Building (USB)  


**Description:**  Math 214 (Applied Linear Algebra) introduces the fundamental concepts of linear algebra, including systems of linear equations, matrix operations,  Euclidean vector spaces, linear independence, span, eigenvalues and eigenvectors. The course provides the foundation needed to understand a wide range of applications of linear algebra, such as linear programming,  linear differential equations and mathematical economics.

**Prerequisites:** Students registering for this class must have completed MATH 116, 156, 186, 276, or 296.

**Restrictions:**  No credit will be granted to students who have completed or are currently enrolled in MATH 217, 417, 419, or 420.

**Intended Audience:** The Math 214–215 sequence is designed for engineering students who need a stronger foundation in linear algebra and less emphasis on differential equations. It serves as an alternative to the Math 215–216 sequence and is not intended for mathematics majors. Students preparing for a mathematics degree should take Math 217 as their linear algebra course.

**Textbook:** The textbook is *Linear Algebra with Applications* by Otto Bretscher. The course will cover Chapters 1–3 and 5–8, excluding sections 5.5, 7.6 and 8.2. The textbook will be used for assigned readings, in-class problem discussions, and homework exercises.

### Grading Policy:

There will be attendance, group quizzes, two midterm exams, and a final exam. 

<table class="grading-table">
  <thead>
    <tr>
      <th>Component</th>
      <th>Weight</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Gateway</td>
      <td>5%</td>
    </tr>
    <tr>
      <td>Attendance</td>
      <td>5%</td>
    </tr>
    <tr>
      <td>Written Homework</td>
      <td>15%</td>
    </tr>
    <tr>
      <td>Webwork</td>
      <td>15%</td>
    </tr>
    <tr>
      <td>Projects</td>
      <td>15% (5% each)</td>
    </tr>
    <tr>
      <td>Two Midterms</td>
      <td>30% (15% each)</td>
    </tr>
    <tr>
      <td>Final Exam</td>
      <td>15%</td>
    </tr>
    <tr>
      <td>Bonus Homework</td>
      <td>1%</td>
    </tr>
  </tbody>
</table>


<style>
.grading-table {
  width: 50%;
  margin: 0 auto 1.5em;
  border-collapse: collapse;
  text-align: center;
  font-size: 0.95em;
  border: 1px solid var(--table-border);
  border-radius: 6px;
  overflow: hidden;
}

.grading-table th,
.grading-table td {
  padding: 6px;
  border-bottom: 1px solid var(--table-border);
}

/* header row */
.grading-table th {
  background: color-mix(in srgb, currentColor 12%, transparent);
  font-weight: 600;
}

/* alternating rows */
.grading-table tr:nth-child(even) {
  background: color-mix(in srgb, currentColor 3%, transparent);
}

/* hover effect */
.grading-table tr:hover {
  background: color-mix(in srgb, currentColor 7%, transparent);
}

/* links (if any) */
.grading-table a {
  color: var(--global-theme-color);
  font-weight: 600;
  text-decoration: none;
}

.grading-table a:hover {
  text-decoration: underline;
}

/* light mode defaults */
:root {
  --table-border: #d0d0d0;
}

/* dark mode overrides */
@media (prefers-color-scheme: dark) {
  :root {
    --table-border: #444;
  }
}
</style>

### Accommodations:


The University of Michigan is committed to providing equal opportunities for participation in all classes, programs, services, and activities. Students with disabilities may request accommodations by contacting the Services for Students with Disabilities (SSD) Office, located at G664 Haven Hall. SSD can be reached by phone at 734-763-3000 or through its website at [ssd.umich.edu](https://ssd.umich.edu). Once eligibility for an accommodation has been determined, the approved accommodation will appear in SSD’s Accommodate system. Please use Accommodate to request that this information be shared with me at the beginning of the term or at least two weeks before the accommodation is needed for an exam, project, or other course requirement.

All students may seek support from Counseling and Psychological Services (CAPS) at [caps.umich.edu](https://caps.umich.edu) and University Health Service (UHS) at [uhs.umich.edu](https://uhs.umich.edu). If personal difficulties are affecting your coursework, please let me know if you feel comfortable doing so. We can discuss appropriate options and possible adjustments related to the course.



### Course Schedule:

<!--
Exam 3 Review<br>
<strong>
  <a href="/assets/teaching/summer24/Quiz5.pdf">Quiz 5</a>
</strong>
-->

<table class="schedule-table">
  <thead>
    <tr>
      <th>Week</th>
      <th>Tuesday</th>
      <th>Thursday</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>1</td>
      <td>
        Introduction, Linear Equations (§1.1, 1.2)
      </td>
      <td>
        Systems of Linear Equations, Matrix Algebra (§1.2, 1.3)
      </td>
    </tr>

    <tr>
      <td>2</td>
      <td>
        Linear Maps (§2.1)
      </td>
      <td>
        Geometry of Linear Maps (§2.2)
      </td>
    </tr>

    <tr>
      <td>3</td>
      <td>
        Composition of Linear Maps (§2.3)
      </td>
      <td>
        Inverses of Linear Maps (§2.4)
      </td>
    </tr>

    <tr>
      <td>4</td>
      <td>
        Subspaces (§3.1)
      </td>
      <td>
        Span, Linear Independence, Basis (§3.2)
      </td>
    </tr>

    <tr>
      <td>5</td>
      <td>
        Dimension (§3.3)
      </td>
      <td>
        Coordinates (§3.4)
      </td>
    </tr>

    <tr>
      <td>6</td>
      <td>
        No Class
      </td>
      <td>
        Review for Exam 1
      </td>
    </tr>

    <tr>
      <td>7</td>
      <td>
        Orthogonality (§5.1)
      </td>
      <td>
        Gram-Schmidt, QR Factorization (§5.2)
      </td>
    </tr>

    <tr>
      <td>8</td>
      <td>
        Fall Break
      </td>
      <td>
        Orthogonal Matrices, Least Squares (§5.3-5.4)
      </td>
    </tr>

    <tr>
      <td>9</td>
      <td>
        Determinants I (§6.1-6.2)
      </td>
      <td>
        Determinants II (§6.2-6.3)
      </td>
    </tr>

    <tr>
      <td>10</td>
      <td>
        Review for Exam 2
      </td>
      <td>
        Review for Exam 2
      </td>
    </tr>
    
    
    <tr>
      <td>11</td>
      <td>
        Diagonalization
      </td>
      <td>
       Eigenvalues and Eigenvectors
      </td>
    </tr>
    
  </tbody>
</table>

<style>
.schedule-table {
  width: 100%;
  border-collapse: collapse;
  margin: 1.5em 0;
  font-size: 0.95em;
  text-align: center;
  border: 1px solid var(--table-border);
  border-radius: 6px;
  overflow: hidden;
}

.schedule-table th,
.schedule-table td {
  padding: 6px;
  border-bottom: 1px solid var(--table-border);
}

/* header row */
.schedule-table th {
  background: color-mix(in srgb, currentColor 12%, transparent);
  font-weight: 600;
}

/* alternating rows */
.schedule-table tr:nth-child(even) {
  background: color-mix(in srgb, currentColor 3%, transparent);
}

/* hover effect */
.schedule-table tr:hover {
  background: color-mix(in srgb, currentColor 7%, transparent);
}

/* links */
.schedule-table a {
  color: var(--global-theme-color);
  font-weight: 600;
  text-decoration: none;
}

.schedule-table a:hover {
  text-decoration: underline;
}

/* light mode defaults */
:root {
  --table-border: #d0d0d0;
}

/* dark mode overrides */
@media (prefers-color-scheme: dark) {
  :root {
    --table-border: #444;
  }
}
</style>
