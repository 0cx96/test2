# GitHub import PoC files

Upload this folder to a public GitHub repository, then visit:

- `https://matlab.mathworks.com/open/github/v1?repo=<owner>/<repo>&file=01_html_exec.html`
- `https://matlab.mathworks.com/open/github/v1?repo=<owner>/<repo>&file=02_cors_authnz.html`
- `https://matlab.mathworks.com/open/github/v1?repo=<owner>/<repo>&file=03_cors_artifacts.html`
- `https://matlab.mathworks.com/open/github/v1?repo=<owner>/<repo>&file=04_cors_dump.html`

Expected if the imported HTML is rendered on `matlab-2b.mathworks.com`:
- `01_html_exec.html` title/body: `HTML_RENDERED`
- `02_cors_authnz.html` title: `CORS_AUTH_OK`, body shows `status=200`, `authenticated=true`, `hasAuthToken=true`
- `03_cors_artifacts.html` title: `CORS_ARTIFACTS_OK` (if that endpoint also grants CORS)
- `04_cors_dump.html` title: `CORS_DUMP_OK` and displays the JSON response; contains session tokens, do not share the output.

If the file opens in the MATLAB Editor as text, the scripts will not run.
