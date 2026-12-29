---
name: managing-gurusup-organization
description: "Use when the user asks about members, invitations, roles, who can read which knowledge categories, the plan, usage or extra usage, organization settings or setup progress, OR when you are about to call members.set_role, members.remove, members.set_categories, permissions.set_category, invitations.create, invitations.cancel, organization.rename, organization.set_timezone, value.update_settings, value.create_kind, value.update_kind, value.decide_kind, value.assign_routine or value.classify_now. Also when the user asks about the value delivered, the time and cost saved or the return on what the organization pays (value.summary, value.kinds)."
---
# Managing your Gurusup organization

Members, invitations, roles, knowledge categories, the plan and the organization's settings. Membership, source access and category grants together decide what each person can read.

Before acting, read the full guide from Gurusup: call the Gurusup `learn` tool with `topic="managing-gurusup-organization"`. Follow the guide it returns: it is the source of truth and changes as Gurusup does. If it returns a list of topics instead of the guide, this part of Gurusup is not available for this organization: say so instead of improvising.

## Hard rules

- Describe usage as a percentage with the renewal date or in euros, and extra usage in euros before discount. Credits and tokens are internal units. Never mention them or quota.
- Almost everything here is for organization admins. Members can check whether work can start with `billing.credit_access`. Reserve balances and task usage from `billing.credits` for organization admins. Members can also read `organization.settings`, `billing.access` and `setup.status`, and change their own name and avatar.
- Confirm before inviting, removing someone, changing a role or changing who reads a category. Name the person and explain the effect.
- Category and member-category changes replace the whole list: include everyone and everything that should keep access.
- Payments and plan changes happen in the web app (Settings → Billing → Plans), not here. Share the link when an admin needs to upgrade.
