# Field note: social engineering seen live
[AI Revised]

**Date:** December 3, 2026, evening (Central Time)
**Type:** Real-world observation. I heard both ends of the call, and I made the call on what the shop would allow.
**Topic:** Social engineering against a customer-support phone line, plus the security risk it brought into the shop

---

## Setting

A walk-in client came into the tattoo shop. Someone had just dropped her off with bags of all her belongings, and she looked disheveled. She said she'd just gotten out of the hospital and has cancer. She wanted a tattoo, but she couldn't get into her Chime card account (Chime is an online bank) because she had nothing on her: no phone and no way to verify herself. She used the shop phone on speaker to call Chime support, so I heard both the agent and her.

I don't know her full story, and I don't need to. Someone can really be struggling and still be a security risk. Both can be true at once.

---

## What I saw on the call

She sounded elderly, confused, and upset. Her emotions swung between begging and anger, and it was understandable.

1. **She pushed to get escalated.** She kept asking for a manager, and she was angry, persistent, and knew enough details that the agent passed her up to a supervisor. The supervisor had **escalated privileges**, meaning more power to override checks and change the account.
2. **She kept repeating the same phrase,** over and over.
3. **She acted helpless with the technology.** When they mentioned an app, she talked about it like it was a confusing thing. It was almost like she was asking the agent to download it and do it for her.
4. **She only gave out public information.** Every detail she gave could be found online about her. That was enough, said the right way and with the right emotion, to get her most of the way into the account.

As far as I could tell it really was her account. **But what if it wasn't her?** An attacker could do the exact same thing, using the same public details and the same emotions, and get the same result. That's how social engineers work.

---

## The shop's side: where I drew the line

The last step was email. Chime needed her to verify through her email, so she was going to log into her email from the shop's devices.

- My boss, the shop owner, struggles with tech. I'm the one who fixes everything, his email included. He was looking to me to make the call.
- I told him: "Bro, this is where I draw the line. I feel uncomfortable." He backed me and told her no.
- She didn't get the tattoo. She didn't have the money, and we'd already done enough.
- I also told her she might want to save her money, given what she was going through.

**Why that was the right call:**

- **Shared device risk:** Letting an unknown person sign into her accounts on a business computer or phone can leave her login saved there, mix her data with the shop's, or bring in malware if she opens the wrong thing. It also exposes the shop's own logged-in accounts, like the owner's email, to her.
- **Trust boundary:** That's the line between what you control and what you don't. The shop's devices are inside it, and a stranger is outside it. Helping her make a phone call was fine. Putting her on our devices with her accounts crossed that line.
- **Scope creep:** Each step seemed small, from a phone call to an escalation to email access. This is how social engineering and plain over-helping both work: a little more at a time, until you've handed over far more than you meant to.
- **The human in the loop was me:** The owner relied on me as the security check. I said no while she was upset, which is exactly the moment people usually give in.

---

## Terms

- **Social engineering:** Hacking people instead of computers. The attacker gets someone to give access or information by manipulating them, not by breaking software. (I called it "social hacking" in my raw notes.)
- **Vishing (voice phishing):** Social engineering done over a phone call.
- **Pretext / pretexting:** The story or role an attacker plays to make a request seem normal, like "confused elderly customer who lost everything." A real pretext and a fake one look the same to the agent.
- **The human element / human in the loop:** The person in a security process who can make judgment calls. People are usually the weakest link in the security chain, because they can be pressured, rushed, or made to feel sorry for someone.
- **Escalation:** Being passed up to someone with more authority. In attacks, pushing for a manager is a deliberate move, because the manager can override the rules the first agent had to follow.
- **Privilege escalation:** Getting more access than you started with. Normally a technical term, but here it happened socially: going from a front-line agent to a supervisor who can do more.
- **Knowledge-based authentication (KBA):** Proving who you are by answering questions, like your birthday, address, mother's maiden name, or last four digits. **This is the weak spot I saw.** If the answers are public, KBA proves nothing.
- **OSINT (Open Source Intelligence):** Information that's publicly available, like social media, people-search sites, public records, and old data breaches. An attacker gathers this first, then uses it as the "answers" to the knowledge questions.
- **Account takeover (ATO):** When an attacker gets control of someone else's account. Calling the support line is one of the most common ways it happens.
- **Emotional manipulation:** Using emotions like anger, urgency, sympathy, or confusion to make the target skip steps. Social engineers often lean on:
  - **Urgency:** "I need this now."
  - **Sympathy:** "I've lost everything."
  - **Pressure, anger, or intimidation:** making the agent want the call to end.
  - **Persistence:** wearing the agent down until they give in.
- **Feigned helplessness:** Acting confused about technology, like asking the agent to "just do it" for you. This gets the agent to take over and skip the self-service checks, such as a code sent through the app.
- **Shared device risk:** The danger of someone else using your device for their accounts, or you using theirs. Logins, files, and malware can cross over.
- **Trust boundary:** The line between what you control and trust and what you don't.
- **Scope creep:** A request slowly growing, one small step at a time, past what you agreed to.

---

## Why it worked: the attack pattern

| Step | What happened | What an attacker would be doing |
|---|---|---|
| 1. Recon | She already knew her personal details | Collecting OSINT about the victim before calling |
| 2. Pretext | Confused elderly customer who lost everything | Choosing a story that makes people want to help |
| 3. Emotional pressure | Begging, then anger | Making the agent uncomfortable so they bend rules |
| 4. Escalation | Kept demanding a manager | Getting to someone who can override checks |
| 5. Repetition | Same phrase again and again | Wearing the agent down and staying on script |
| 6. Helplessness | Confused by the app | Getting the agent to skip app or code checks |
| 7. Pass KBA | Answered with public info | Passing weak identity checks with OSINT |
| 8. Final step | Wanted to log into email on shop devices | Getting onto a new device or system. **Stopped here: I said no.** |

---

## Defender takeaways

- **Public information shouldn't count as proof of identity.** Knowledge-based questions are weak because the answers are often online.
- **Stronger checks are things only the real person has:** a code sent to a phone or app they already set up, a security key, or a PIN set up ahead of time that isn't written anywhere public. These are forms of **multi-factor authentication (MFA)**.
- **Emotion is a red flag, not proof.** Strong emotion doesn't prove someone is lying, but it's exactly what an attacker uses. The process should hold even when the caller is upset.
- **Escalation should add checks, not remove them.** A supervisor with more power should need more proof.
- **Don't let outsiders sign into their accounts on business devices.** Help in other ways, but keep the trust boundary.
- **Saying no kindly is a security skill.** It's easy to keep helping one more step. Knowing where to stop is the job.
- **For my own accounts:**
  - Set an account PIN or passphrase with my phone carrier and bank, so a caller can't get in with public info alone.
  - Turn on MFA everywhere, preferably with an app, not text messages.
  - Use answers to security questions that are fake but memorized (memory palace) instead of true answers someone could look up.
- **For the shop:** The owner's email and accounts need MFA and a password manager, since I'm the one fixing them anyway.

---

## Questions to look into later

- What's SIM swapping, and how does it use this same support-call trick against phone carriers?
- How do companies train support agents to resist social engineering?
- Is there a TryHackMe or pwn.college room on social engineering or OSINT?
- What's a simple security policy a small shop could follow for walk-ins asking to use the phone or computer?
