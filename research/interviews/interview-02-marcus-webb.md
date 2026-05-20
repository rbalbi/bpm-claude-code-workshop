# Interview Transcript — Marcus Webb
**Date:** February 14, 2025
**Interviewer:** Priya Nair, SterileFlow Product Research
**Participant:** Marcus Webb, Facilities Manager, Memorial Southwest Hospital, Houston TX
**Duration:** 44 minutes
**Method:** Video call (Zoom)
**Note:** Lightly edited for readability. Marcus shared his screen briefly to show his tracking spreadsheet — described in transcript.

---

**Priya:** Marcus, I appreciate you carving out time. You're one of our most active users and we've gotten a lot of great feedback from you via support tickets, so I wanted to make sure we talked directly.

**Marcus:** Yeah, for sure. I actually have a lot of thoughts. [laughs] You probably know that already from my tickets.

**Priya:** We do, and we love it — that's exactly why I'm here. Can you start by walking me through how you currently manage the garment pickup process day-to-day?

**Marcus:** Okay yeah, so — let me actually share my screen real quick. [screen share] So this is what I'm working with. This is a Google Sheet I built. Column A is the request date, B is the garment type and quantity, C is estimated return — which I'm entering manually based on what your app tells me, which is basically nothing, so I'm estimating from past experience — D is actual return date, E is variance, and then I have a formula that flags if a pickup is overdue by more than four hours.

**Priya:** You built this yourself?

**Marcus:** Yeah. I mean, I had to. Your app doesn't give me this. I need to know — at any given moment — what's in the pipeline. How many pickups are outstanding, what's the expected return on each one, have any gone overdue. And your app... I mean, I can submit a request and I can see a history of requests, but there's no status. There's no "this one is at the cleaner." It just disappears until it shows up at the door.

**Priya:** How long does maintaining this spreadsheet take you per week?

**Marcus:** Ugh. Honestly, probably 45 minutes, maybe an hour if there's been issues. And that's not even counting the time I spend on follow-up when something's delayed. Because the way I find out about delays is — I don't. It just goes overdue on my sheet and I start calling. That's my alert system. A cell turning red in a spreadsheet.

**Priya:** [laughs] Okay, so what would the ideal system look like for you? What data do you actually need?

**Marcus:** Okay so — and I've thought about this a lot — I need a few things. First, real-time status per pickup. Not per hospital, per pickup. I want to know: this specific batch, submitted on this date, is currently "at cleaning partner," expected return Tuesday 8am. That's step one.

Second, I want proactive alerts. I do not want to check a screen every thirty minutes. I want to be notified — push, email, whatever — if a pickup is delayed more than, let's say, two hours from the estimated return window. And I want to set that threshold myself. Some pickups are less critical, I don't need to know about a two-hour slip. Other ones — anything involving OR garments — I want to know immediately.

**Priya:** Are those urgency levels something you'd want to set at the time of request, or as a rule?

**Marcus:** Both, ideally. Like, I want to be able to say "ICU garments are always high priority, alert me immediately." But I also want to flag individual requests if they're urgent. Like, "this one specifically, I need by 6am, tell me if that's at risk."

**Priya:** Got it. You mentioned integrations when you wrote in to support. Can you talk about that?

**Marcus:** Yeah, so — we use Hippo for facilities management and we have a supply chain tool that's integrated with our EHR. Right now SterileFlow is completely siloed. I'd love to get SterileFlow data into Hippo so I can see my laundry SLA alongside all my other operational metrics. And honestly even just a webhook — if you give me a webhook, I'll wire it up myself. I already have a Zapier account. I just need a data feed.

**Priya:** If we gave you webhook notifications for status changes, would that solve the immediate problem?

**Marcus:** That would solve like 70% of it, honestly. The other 30% is the reporting. Right now if my director asks me, "how is our laundry vendor performing?" — I have to compile that from my spreadsheet. I'd want to export a report from SterileFlow directly. On-time rate, average turnaround per garment type, any SLA breaches. Monthly report, PDF or CSV, I don't care which.

**Priya:** Is there anything about the current app experience that works well for you?

**Marcus:** Yeah, the request flow is good. Simple, fast, I can do it from my phone in about twenty seconds. And the driver confirmation — when I get the confirmation that pickup happened — that part's useful. That's basically my only status touchpoint right now. Pickup confirmed. And then nothing until delivery.

**Priya:** So the gap is everything in between.

**Marcus:** Everything in between. It's like — imagine if you ordered on DoorDash and the only notifications you got were "order placed" and "delivered." No "restaurant preparing," no "driver picking up," no map. You'd go crazy. That's what your app is right now. And for me, this isn't lunch, this is OR scrubs. The stakes are a little higher.

**Priya:** [laughs] That is a very good analogy. I'm writing that down.

**Marcus:** Use it. I want a royalty. [laughs]

**Priya:** Last thing — if we built even a basic version of what you described, would it change your satisfaction with SterileFlow?

**Marcus:** Yeah, without question. I mean — look, the service itself is good. The pickups are reliable, the quality is fine, the pricing is fair. The product is just... immature. It feels like a v1. And I'm a patient guy, I've been here since month one with you in Houston. But my director is asking me every quarter whether we should look at alternatives. And the honest answer is I don't know what alternatives look like yet, but the visibility thing is a real gap that I can't explain away forever.

**Priya:** Marcus, this was incredibly detailed and useful. Thank you.

**Marcus:** Yeah, anytime. Seriously, if you want to do a beta on anything you're building, put me on the list.

---

*End of transcript.*
