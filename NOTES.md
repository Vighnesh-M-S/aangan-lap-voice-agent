# Notes

## What I planned for

The seven checks run in order, and the prompt also covers the things real customers do on a call.

Customers sometimes answer out of order, or give two details in one sentence, for example "meri dukaan hai, mere aur bhai ke naam pe". The agent checks the conversation before every question and skips what is already answered.

Disqualification can happen at any point. The failing cases are agricultural land, no original documents, cash income, no income, not accepting 75 lakh, and not accepting a tenure between 3 and 15 years.

If the amount is over 75 lakh, the agent explains the limit and asks whether 75 lakh works. I used the same pattern for tenure, and the agent offers 3 or 15 years before disqualifying.

A transfer applies when there is an existing loan on the property, or when the customer wants a lower EMI. "Original documents are with the bank" also means there is already a loan on the property. A loan on a car, or on another property, is not a transfer case.

The agent goes back for any skipped questions before the handoff.

If the customer is busy or driving, the agent asks for a callback time. If someone else picks up, the agent asks when to call and does not pitch to that person. A wrong number is handled as well.

If the customer is not intrested, the agent tries once with a reason, and then accepts the refusal.

The prompt also covers "Is this a fraud call?", "How did you get my number?", "Are you a bot?", and questions about the intrest rate. The agent never makes up a rate.

Bad transcripts are expected. Numbers can be misheard, for example pachaas and pachattar, or fifteen and fifty, and "cash" can come through as "case". The agent repeats numbers back once and confirms before disqualifying anyone. If the customer changes an answer only after being told they do not qualify, the agent keeps the original answer.

Cases the brief does not cover, such as a property only in a parent's name or pension income, are noted for the expert instead of being disqualified. I did not want the agent inventing rules.

## What I changed after testing

On call 01, version 1 used "bol raha hoon", which is a male verb, with a female voice. There was no name or company. The agent gave up on the first "no", used textbook Hindi such as "ruchi rakhte hain", said goodbye twice, and did not hang up. Version 2 added the name, the company, strict gender verbs, a short pitch, and everyday Hinglish.

Bolna blocked the agent as "disallowed content" when I pasted the full prompt. A cold call about a pre-approved loan that asks about cash income and property papers looks like a loan scam to their filter. I added a compliance section, covering existing customers, no OTP or payments at any point, an honest statement that this is an AI, and an opt-out. After that, the prompt went through.

Call 02, on version 2, worked from end to end. The agent still repeated every answer, used my name in every line, asked about occupation and income in one long turn, read out "house/flat", and cut me off mid sentence. Version 3 fixed these points. I also replaced Bolna's default hangup prompt, because it ends the call on "thank you", which people say in the middle of a call.

On call 03, version 3 followed a change in which I had asked the agent to write Hindi in Devanagari, in order to fix pronounciation. "Samajh" had sounded like "saamaj". The agent mostly ignored that rule and mixed the two scripts. I removed the rule and used Bolna's pronounciation dictionary instead. The "Polite" latency preset was too slow, so I switched to custom settings of 250 ms and 400 ms.

Call 04, on version 3, covered cash income, a request for 1 crore, and a tenure of 20 years. Version 3 still handed the customer to the senior expert. This was the main failure, and it is the reason version 4 has the full eligibility rules.

Calls 05 and 06, on version 4, behaved correctly. On call 05, a request for 1 crore was followed by an offer of 75 lakh, cash income was confirmed, and the customer was disqualified. On call 06, documents held by the bank led to a question about whether the loan is on this flat, and the call was then transfered.

## Known issues, and what I would do next

The agent still repeats the customer's answer sometimes. It also adds an extra line after the closing line, before hanging up. The word "hai" is still mispronouned, and I added it to the dictionary after the last call.

I did not get to test a customer changing an answer after disqualification, an English call, a busy or callback call, or someone else picking up.

Next, I would set up automated test conversations, so that every prompt change is checked against all of the scenarios, and not only the ones I had time to call.
