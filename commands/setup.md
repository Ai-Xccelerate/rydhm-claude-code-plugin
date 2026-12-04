---
description: Set up (or finish setting up) a Rydhm Guide for this app, from the code to an approval link.
argument-hint: "[what you want, e.g. a getting-started checklist of the 3 must-do tasks]"
---

Set up a Rydhm Guide for the web app in this repository, following the `rydhm-guide` skill step by step.

What the person asked for (may be empty): $ARGUMENTS

1. If the Rydhm tools are missing, connect first (skill §0): `npx -y @rydhm/cli@0.1.0 login`, and tell the
   person to check the code and press **Connect** in their browser. If only `rydhm_sign_in` is listed,
   call it and show them the link and the code.
2. `list_guides`, then `get_setup_status`, and follow each step's `next`.
3. Read the routes and the labels on screen, then draft walkthroughs, page targets (with
   `data-rydhm` anchors in the code), features and announcements through the tools.
4. Install the script with the publishable key and signed `identify()` (the secret only in a server
   environment variable), add `rydhm.used()` calls, and run `npx -y @rydhm/cli@0.1.0 doctor`.
5. Test with `check_walkthrough` and `ask_guide`, fix what fails.
6. Call `request_go_live` and give the person the approval link. Put the code on a new branch and open a
   pull request; never push to the default branch.

Finish with a short summary: what you drafted, what you changed in the code, the approval link, and
the pull request. Remind the person that nothing is live until they press **Approve and turn on** in
Rydhm.
