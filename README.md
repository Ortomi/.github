# Ortomi .github

Organization-wide defaults for every Ortomi repo that does not define its own.

- `.github/ISSUE_TEMPLATE/` holds the default issue forms: **Bug**, **Feature** and **Task**. Each sets its issue type and starting labels. A repo that has its own `.github/ISSUE_TEMPLATE/` overrides these.
- Blank issues stay enabled as a fallback; they get no type and keep `needs-triage` until someone types them.

Issue types, labels and triage rules are documented in `docs/ISSUE_GUIDE.md` in `headquarter`.

GitHub only applies these defaults when this repository is public.
