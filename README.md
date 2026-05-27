# Louie Fisher

I am building MaintainOps, a maintenance operations web app for facilities teams that need clearer control over work orders, equipment, parts, requests, preventive maintenance, and team workflows.

## Main Project

### MaintainOps

- Live app: [loufish727.github.io/MaintainOps](https://loufish727.github.io/MaintainOps/)
- Source: [github.com/loufish727/MaintainOps](https://github.com/loufish727/MaintainOps)

MaintainOps is a Supabase-backed operations platform with:

- work orders and Quick Fix workflows
- equipment, locations, and asset status tracking
- internal and public maintenance requests
- parts inventory and usage history
- preventive maintenance and procedures
- team roles, messages, comments, photos, and activity history

Current engineering focus:

- production hardening
- Row Level Security review
- auth verification flow
- modularizing a large legacy `app.js`
- LFES-controlled refactoring with smoke tests, live verification, and documented rollback paths

## Supporting Work

- [loufish727.github.io](https://github.com/loufish727/loufish727.github.io) is the public front door for MaintainOps.
- [SimpleCart](https://loufish727.github.io/simplecart/) is a smaller side project preserved under the Pages site.

## Review Starting Points

- [Current handoff](https://github.com/loufish727/MaintainOps/blob/main/docs/CURRENT_HANDOFF.md)
- [Modularization plan](https://github.com/loufish727/MaintainOps/blob/main/docs/LFES/audits/APP_JS_MODULARIZATION_PLAN.md)
- [QA log](https://github.com/loufish727/MaintainOps/blob/main/docs/QA_LOG.md)
- [RLS live checkpoint](https://github.com/loufish727/MaintainOps/blob/main/docs/LFES/audits/RLS_LIVE_CHECKPOINT_2026-05-27.md)
