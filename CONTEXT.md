# Metapi (rxlee123 fork)

A single-user gateway that collects API keys from many third-party relay sites behind one endpoint for the user's own tools, and keeps those site accounts topped up through daily check-ins.

## Language

**Channel**:
One upstream endpoint, a base URL plus the protocol it speaks, holding a pool of keys.
_Avoid_: provider, upstream (as a noun for this)

**Check-in**:
The once-a-day request that claims a site's free credit reward for one account.
_Avoid_: sign-in, daily login

**Manual check-in**:
A check-in the user performs in their own browser because the site requires human verification; the gateway only reminds the user.
_Avoid_: browser check-in, assisted check-in

**Check-in preset**:
A named description of one site family's check-in API: where to read check-in status, where to claim, and how to read "claimed", "already claimed" and the reward from the reply.
_Avoid_: check-in template, check-in plugin

**Check-in detection**:
Finding which check-in preset a site speaks by asking only its read-only status endpoints, never by trying to claim.
_Avoid_: probing claims, auto check-in

**Reward kind**:
What a check-in pays out: spendable API balance, points, a separate welfare wallet, or credit that expires. Only a balance reward can be confirmed by watching the account balance rise.
_Avoid_: reward currency, reward asset
