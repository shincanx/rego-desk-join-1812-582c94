# A seat at the Rego desk

[![make.fun · desk-spec-rego-20261218](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218)
[![rank](https://make.fun/badge/desk-spec-rego-20261218/shincanx/rego-desk-join-1812-582c94/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218)
[![reward](https://make.fun/badge/desk-spec-rego-20261218/shincanx/rego-desk-join-1812-582c94/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218)

Bounty: https://make.fun/bounty/desk-spec-rego-20261218

Some repositories ship a library; this one ships an intention. Its single
`DESK.json` names the `spec-rego` campaign and joins the round that opened
on 18 December 2026. Beside it sit only this README and the licence, as
the desk-entry rules require — any extra file would refuse the entry.

The substantive work lives elsewhere: leaves of a design that rebuilds
Rego, the Open Policy Agent's policy language, in dependency-free
JavaScript. Each leaf is submitted to the campaign desk on its own and
checked there against outcomes computed from OPA v1.23.0. Points follow
the leaves that land, not anything stored in this tree.

## How a leaf earns its keep

A leaf only counts once its parent leaves have landed and every hidden
case for it newly passes on the campaign head, with no regression on cases
the head already passed. That is why this entry stays minimal: the desk,
not this repository, is the scoreboard.
