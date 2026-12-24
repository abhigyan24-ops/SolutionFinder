# Solution Finder

A practice site for Class 8 maths, following the CBSE / DAV syllabus. Students check their homework answers with calculators and take short timed quizzes.

I made the first version in 2020, when I was in Class 8, on Google Sites with plain JavaScript. This is the 2025 rebuild with Next.js and TypeScript.

## What it does

- **Answer checkers** for 12 of the 16 chapters, including compound interest, mensuration and linear equations.
- **Timed quizzes** for 3 chapters so far: Squares & Square Roots, Cubes & Cube Roots, Linear Equation in One Variable. Each has 10 questions and a 20-minute limit.
- **Certificates.** A score of 80% or more lets the student download a certificate image, made in the browser.
- **Leaderboard preview** with example data. Real scores are not stored.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS 4, Framer Motion and html2canvas. Everything runs in the browser, so there is no database.

## Run it

```bash
git clone https://github.com/abhigyan24-ops/SolutionFinder.git
cd SolutionFinder
npm ci
npm run dev
```

Open http://localhost:3000. Use `npm run build` for a production build.

## Chapters

1. Squares & Square Roots
2. Cubes & Cube Roots
3. Exponents & Radicals
4. Direct & Inverse Variation
5. Profit, Loss & Discount
6. Compound Interest
7. Algebraic Identities
8. Polynomials
9. Linear Equation in One Variable
10. Parallel Lines
11. Understanding Quadrilaterals
12. Construction of Quadrilaterals
13. Introduction to Graphs
14. Mensuration
15. Statistics & Probability
16. Rotational Symmetry

## Still to do

- Quizzes for the other 13 chapters
- Answer checkers for the last 4 chapters
- A real leaderboard, which needs accounts and a database
