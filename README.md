# Aangan Capital – LAP Qualification Voice Agent

This is a voice agent that calls existing Aangan Capital customers about a pre-approved Loan Against Property offer of up to ₹75 lakh. It checks eligibility on seven points and hands qualified leads to a senior loan expert. It is built on Bolna.

Recordings, transcripts, and the final prompt are in the Drive folder: <Drive link>

## Repo

The prompt versions I tested are in `prompts/system_prompt_v1_test.md` through `prompts/system_prompt_v4.md`. Version 4 is the final one. The Bolna settings for the model, the voice, speech to text, latency, and the pronounciation dictionary are in `config/bolna_agent.md`. Each test call has a short log in `test-logs/`, covering what I tested, what broke, and what I changed. `NOTES.md` records the situations I planned for, and what I changed after testing.

## Call flow

The call starts by confirming identity. A wrong person, a customer who is busy, and a request for a callback are handled at this point. If the customer is not intrested, the agent retries once.

The agent then pitches the offer and collects seven details in order, skipping anything that has already been answered. The order is property type, ownership, original documents, loan amount, occupation, income mode, market value, and tenure.

At any point, a confirmed failing answer leads to disqualification. If there is an existing loan on the property, the call is routed to a transfer specialist.

Before the handoff, the agent goes back for any skipped detail, and then hands the customer to the senior loan expert.

## How the prompt evolved

Version 1 was a baseline written in Bolna, to check that the setup works.

Version 2 added the name, the company, the gender verbs, the seven questions, and the handoff. On call 01 the agent had used male verbs with a female voice, had given no introduction, and had given up on the first "no".

Version 3 added our hangup prompt, reduced the repetition of answers, and limited the agent to one question per turn. On call 02 the agent said goodbye twice, repeated every answer, and cut me off mid sentence.

Version 4 added the eligibility rules, the 75 lakh cap, the tenure limits, transfer, disqualification, speech-to-text handling, callback, and a compliance section. On call 04, version 3 had handed an ineligable customer, with cash income, a request for 1 crore, and a tenure of 20 years, to the expert.

## Design decisions

The agent is free-flowing, and it is not an IVR. Customers answer out of order and mix several details into one sentence. A fixed tree cannot handle that.

The model is gpt-4.1, and not the mini model. Getting the rules right matters more than reducing latency. Latency is handled with custom endpointing instead.

The hangup prompt is our own, and not Bolna's default. The default ends the call on "thank you", which customers in India say in the middle of a conversation.

The agent confirms an answer before disqualifying the customer. It reads a speech-to-text transcript, so "cash" and "case", or "pachaas" and "pachattar", can be misheard. It confirms the answer once before acting.

Documents held by a bank lead to a transfer, and not to disqualification. Original papers held by a lender mean there is already a loan on the property.

The agent does not invent rules. Cases the brief does not cover, such as a property in a parent's name or pension income, are noted for the expert and are not treated as a failure.

A compliance section was added because Bolna's safety filter flagged the first full prompt as resembling a loan-scam call. Stating the legitimate context fixed it. That context is existing customers, no OTP or payments, a clear statement that the caller is an AI, and an opt-out.

Hindi is written in Roman script, and words that are mispronounced are corrected in Bolna's pronounciation dictionary. Asking the model to write Devanagari did not work reliably.

Bolna already passes the chat history and the latest transcript to the model, so `conversation_history` and `customer_utterance` are not injected again as variables. The prompt tells the agent how to use them.
