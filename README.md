# MindMetric AI

A self-contained, browser-based adaptive reasoning assessment prototype.

## Run
Open `index.html` in a modern browser. No server, API key, account, or installation is required.

## Features
- Timed sessions (10, 20, 30, or 45 minutes)
- 10, 20, or 30-question sessions
- Beginner, intermediate, or advanced starting level
- Learning mode and assessment mode
- Five reasoning domains: numerical, formal logic, verbal, spatial, and abstract
- Rule-based adaptive difficulty: the next question is selected toward a higher or lower level based on the previous answered question
- Explanations, domain breakdown, downloadable report
- Browser-local attempt history using localStorage

## Important limitations
This is an educational prototype, not a standardized or clinically validated IQ test. It does not estimate IQ or population percentile. The adaptive engine is rule-based, not a trained AI model; the question bank and difficulty labels have not undergone psychometric calibration. Do not use its score for diagnosis, selection, or high-stakes decisions.

## Production roadmap
1. Commission psychometric validation and age-stratified norming studies.
2. Implement calibrated item-response theory (IRT), item exposure controls, and validated difficulty parameters.
3. Add an AI-generated question service only behind expert review, answer verification, and item-quality checks.
4. Add secure backend accounts, encrypted storage, consent, deletion/export controls, and accessibility review.
5. Conduct independent security, fairness, reliability, and bias audits.
