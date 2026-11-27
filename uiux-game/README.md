# Design Detective — HCI quiz
10 questions adapted from UI_UX_GAME.pptx. PHP sessions track each browser's progress. No database or JavaScript required. The interface examples are intentionally static, including examples of poor usability.

## Local run
From this directory: `php -S localhost:8000 -t public` then visit http://localhost:8000.

## Render deployment
1. Create a GitHub repository and upload the contents of this directory (Dockerfile at repository root).
2. In Render create a new Web Service and connect the repository.
3. Choose Docker as runtime; use the root directory and default Dockerfile. Select an available instance plan and deploy.
4. Open the generated onrender.com URL and share it with students.
Alternatively use the render.yaml Blueprint.

PHP session storage is local to the instance; progress may reset on redeploy/restart. Scores are shown to each student, not collected centrally. Students enter their name for the certificate; it is kept in their PHP session only. The score and answer review are revealed after all 10 answers. Every finisher receives a certificate, regardless of score. Use Print / Save certificate as PDF and select Save as PDF in the browser print dialog. No centralized records or certificate verification service is included.
