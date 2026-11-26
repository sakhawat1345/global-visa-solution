# Global Visa Solution — Starter Website

A responsive English-language website for independent Australia visa information and preliminary applicant registration, with country-of-residence options: Saudi Arabia, Maldives, Malaysia, UAE, Oman, Bangladesh, Other.

## Files
- `index.html` — public site, information and Netlify form
- `styles.css` — visual design, phone/tablet/desktop responsive styles
- `script.js` — mobile menu and year
- `success.html` — form success page
- `privacy.html` — draft privacy notice; **must be reviewed before public intake**
- `netlify.toml` — deployment/security headers

## Deploy from an Android phone (Netlify + GitHub)
1. Create a GitHub repository named `global-visa-solution` (a private repository is recommended initially).
2. Extract the ZIP and upload the **contents of this folder** to the repository root using GitHub's Add file > Upload files (or GitHub web editor). The root must contain `index.html` and `netlify.toml`.
3. On Netlify, choose **Add new project → Import an existing project → GitHub**, authorize the repository, select it, and deploy. No build command is needed; publish directory is `.`.
4. Visit the deployed site and test the menu, WhatsApp buttons and contact form with **your own sample data**.
5. In Netlify, locate **Forms** and inspect `applicant-registration` submissions. Forms typically become recognized after a successful deploy containing the HTML form markup. Confirm form detection is enabled in the Netlify project settings. Ensure any plan limits and anti-spam settings are suitable.
6. Do not share your Netlify login or submission list publicly. Restrict project/team access, enable MFA, configure spam prevention and an appropriate deletion policy.
7. Review `privacy.html` and replace its draft operational wording with truthful business/contact/retention information before advertising the form.
8. If the form is not captured, check Netlify's Forms UI for detection, redeploy, and test again. Static local previews cannot record form submissions.

## Important operational/legal notes
- This is a website starter, **not** a government application gateway, licensed-migration-agent registration or independent case-management admin portal. Admins manage submission access in Netlify's authenticated dashboard; there is no unsafe frontend admin login.
- Do not advertise a verified employer, salary, six vacancies or a real sponsorship without written evidence and authorization.
- Legal requirements for providing migration advice or arranging overseas recruitment vary by country; obtain the necessary professional/legal guidance and permissions before selling regulated services.
- Never collect passport/Iqama images or identity numbers in this basic enquiry form.
- No money is taken by the website. No fee or visa claims are hardcoded.
- Submitters must use official immigration procedures for actual visa applications: https://immi.homeaffairs.gov.au/

## WhatsApp
All public contact links use **+8801605133355**: `https://wa.me/8801605133355`.

## Future enhancements (not included)
Authenticated private applicant dashboard, document vault, case status tracking, email/SMS integrations, appointment scheduling, audit logging and a more complete privacy compliance program.
