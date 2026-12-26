# One-tap setup (repo creation is blocked for the Muse GitHub App: 403)
1. Signed in as @itscuriouseralice, create public repo `curiouser-archive`
   (description in README), tick Add README.
2. Settings -> Applications -> Muse app -> select curiouser-archive, Save.
3. Tell Muse "done" — it pushes all files via Contents API.
Security toggles only the owner can set in web UI (no API tool available):
Settings -> Code security: Secret scanning On, Push protection On,
Dependabot alerts On, CodeQL Set up -> Default.
Branches/Rulesets: protect-main (block force push/deletion, require PR,
bypass: repository admin + Muse app).
Security tab: Private vulnerability reporting On.
In-repo already: SECURITY.md, .gitignore secret patterns, Dependabot config,
CodeQL workflow (workflow file may need manual add — app lacks workflows perm).
