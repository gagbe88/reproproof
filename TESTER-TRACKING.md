# Tester tracking, privacy friendly

## What testers see
Finish all six demo steps at https://gagbe88.github.io/reproproof/ and the page generates a random completion code locally, for example `RP-1A2B-3C4D`. No wallet, account, name, email, or personal data is collected by the demo. Nothing is sent unless the tester clicks the feedback button or shares the code in a public reply.

The feedback button opens a prefilled GitHub issue using `.github/ISSUE_TEMPLATE/tester-feedback.md`, with the completion code and completed steps already filled in. The tester reviews it before submitting. A GitHub account is needed only if they choose that feedback route.

## How George counts testers honestly
1. Count distinct completion codes in GitHub issues labelled `tester-feedback`.
2. Add distinct completion codes shared in X replies or other public feedback.
3. Deduplicate the same code if it appears in more than one place.
4. Do not count page views, likes, impressions, or partial demo runs as testers.
5. Report as: "N testers shared completion codes between DATE and DATE." Do not claim total players unless a separate verified source exists.
6. A completion code is self-reported evidence that the browser demo reached the end. It is not identity proof and not on-chain activity.

Suggested search in the repo: `label:tester-feedback "Completion code:"`

## Optional GoatCounter, disabled
Analytics are disabled in `index.html`: `GOATCOUNTER_CODE` is empty and no analytics script loads.

If George later creates his own GoatCounter account:
1. Create the site in GoatCounter and copy only the site code.
2. Set `GOATCOUNTER_CODE` to that code.
3. Add GoatCounter's official count script with that site code, following GoatCounter's current installation instructions.
4. Update the page privacy wording before publishing, because page views would then be counted by a third party.
5. Keep completion counting separate: GoatCounter page views show interest, distinct completion codes show finished testers. Never present views as testers.

Do not enable analytics with somebody else's account or invent a site code.
