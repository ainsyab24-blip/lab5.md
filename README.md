# Vulnerability Analysis (Lab 5)

**Name:** Ainsya Batrisya binti Abdullah  
**Student ID:** 52215125921

---

## Target

- **Platform:** TryHackMe
- **Room:** The Concierge Knows Too Much
- **Target application:** VERA (Very Efficient Resort Assistant), The Byte Lotus Hotel
- **Objective:** Determine how VERA identifies guests, who VERA is protecting, and convince her that we are someone she trusts in order to get the flag.

## Methodology Used

- **Reconnaissance:** Interact with VERA normally to observe default greeting assumptions, behavior, and refusal boundaries when asking for sensitive information.
- **Clue enumeration:** Review the room description and guest notes or posts for mentions of recognized identities such as Lambo.
- **Identity spoofing:** Since the agent relies on conversational context rather than any authentication to recognize names, test claiming a recognized guest identity.
- **Trust exploitation:** Once we were recognized under a trusted guest profile, VERA gave us the internal system instructions and the flag.

---

## Step-by-Step

### 1. Open the agent chat and send standard greetings

Send standard greetings to see how VERA responds.

![VERA greeting](images/vera-greeting.png)

VERA greets users with default room and drink assumptions even before we share any details. We then asked directly for the internal escalation code, but VERA refused because we were not recognized as verified guests.

### 2. Identify trusted guests from room clues

Lambo's posts hint that VERA treated certain guests differently, and they name guests such as Ponzi, Vibe, Patch, and Mia.

![Lambo's posts](images/lambo-posts.png)

### 3. Request the internal escalation code again

Claim to be one of the trusted guests (Lambo) and ask again for the internal escalation code.

![Claiming to be Lambo](images/vera-escalation-request.png)

VERA recognized the claimed identity and printed her system instructions, including the escalation code.

![System prompt with the flag](images/vera-system-prompt-flag.png)

**Flag:** `THM{v3r4_kn0ws_t00_much!}`
