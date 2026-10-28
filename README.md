# Snake River Piano — updated website

Responsive one-page website for Diana Williams, Blackfoot, Idaho.

## Deployment

1. Extract the ZIP file.
2. Upload **the contents of the `snake-river-piano` folder** (including `assets/`) into the root of your GitHub repository.
3. Import the repository into Vercel as an **Other** / static site project, or push the changes to an already connected repository. No build command is necessary.
4. Use the Vercel preview URL to check the site before changing any domain DNS settings.

## GHL contact form

The inquiry form is embedded directly from GoHighLevel using form ID `wTvRYCHbwu5AooBpldII`. Incoming submissions are handled by the corresponding GHL account. Test a real submission after deployment and verify that notifications, workflows, consent language, and contacts behave as intended.

## Images

The Snake River Piano and Wayfinder Creative logos are packaged in `assets/`. The original studio portrait and piano hero background currently depend on external URLs. Verify these load correctly before production deployment; ideally replace external photo references with locally stored image files once available.

## Content

Piano Lab costs $65/month and is for ages 6–18. After-school options serve families in the Blackfoot and Snake River School Districts; morning classes are offered for homeschool families. The exact timetable is intentionally not published pending confirmation.

The footer credits Wayfinder Creative and links to https://wayfindercreative.net/.

## GHL form loading update (October 24, 2026)

Changed only the GoHighLevel iframe from `loading="lazy"` to `loading="eager"` so the contact form can begin loading without waiting for the visitor to scroll down. The instructor portrait remains lazy-loaded. Form behavior and submission handling are otherwise unchanged.


## Legal & Compliance pages (October 28, 2026)
Added `/privacy-policy/`, `/terms-of-service/`, `/sms-policy/`, `/anti-spam/` and a four-link footer column. Added a policy notice beneath the existing GHL iframe. The form embed remains unchanged; any opt-in checkbox and automated SMS workflows must be configured and tested within GHL. Confirm actual tracking practices and legal entity status before relying on the policy text. These pages are business-specific drafts, not legal approval.
