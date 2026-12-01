# The T2D checklist: run your first Time to Distrust drill

**Time to Distrust (T2D)** is the time it takes an organization to stop trusting one algorithm family everywhere it is used. This checklist takes one service through one drill. Plan on one afternoon.

The same checklist as a page you can print: https://qramm.org/learn/t2d-checklist.html. What T2D is and how to measure it: https://qramm.org/learn/time-to-distrust.html

## Before the drill

- [ ] **One service.** Pick one service you run, not the whole company.
- [ ] **One owner.** One person who can change that service in staging today.
- [ ] **One family.** Start with RSA signatures. Elliptic curves get their own drill on another day.
- [ ] **Where the family is used.** List it for this service: TLS certificates, SSH host keys, code signing, tokens signed with RS256, anything else you find.
- [ ] **A staging copy.** It should use the same certificates, keys and settings as production. If it doesn't, write down how it differs.
- [ ] **What "works again" means.** Write the list of things the service must do before you stop the clock: sign in, call the API, deploy, update.
- [ ] **A time box.** Decide when you stop if it isn't working yet. Stopping at the time box is a result, not a failure.
- [ ] **A way back.** Know how you turn the family back on in staging.
- [ ] **Tell people.** Whoever shares that staging environment should know the date.

## During the drill

- [ ] **Start the clock** when you refuse the family in staging. Write down the time.
- [ ] **Write down everything that breaks,** in the order it breaks.
- [ ] **For each break, three facts:** who fixed it, how long it took, and what they needed that they didn't have (access, a new certificate, a vendor, a code change).
- [ ] **Stop the clock** when everything on your "works again" list works. Write down the time.
- [ ] **Or stop at the time box.** Write "not reached" and how far you got.

## After the drill

- [ ] **Write the result in one line,** so it can be compared with the next one. The form: T2D (family, service): time, measured on a date. An example, with made-up numbers: T2D (RSA signatures, billing API): 9 hours, measured 12 January 2027.
- [ ] **Name the three things that cost the most time.** Give each one an owner and a date.
- [ ] **Write down what you didn't test.** The products you buy are the usual gap.
- [ ] **Ask your vendors** one question at the next renewal: "What's your Time to Distrust, and how would I know?"
- [ ] **Put the next drill on the calendar,** a quarter from now: the same service again, or elliptic curves.

## Three rules for an honest number

- A T2D with no date is a guess.
- "We couldn't finish" is a result, and the most useful one.
- Staging first. Refusing an algorithm family in production is a change, so treat it as one.

## What the number tells you

Hours means you have a switch. Weeks means you have a project.

*Time to Distrust (T2D) is QRAMM's term, not a standard metric.*
