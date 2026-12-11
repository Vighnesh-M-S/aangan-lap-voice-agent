# Call 03: v3 happy path, intrested customer (Hindi)

This call passed, with a few issues.

What worked was clear. The agent waited for me to finish and did not cut me off. Occupation and income were asked seperately, and there was no slash in the options. There was no long summary, and the agent did not invent an intrest rate. The call ended after one thank you, so the hangup prompt worked. The agent also understood "dedh crore" as 1.5 crore.

The issues were as follows.

The test variables were not filled, so the agent said "main bol rahi hoon, se", with an empty name and company. That was my mistake, not the prompt's. The Devanagari output rule was mostly ignored. Replies still came in English letters, with one odd mixed word, "main बोल rahi hoon". The voice still mispronounces "samajh" and "chahenge". "Ji, samajh gayi" was repeated in almost every turn. The polite response also felt too slow after each reply.

For v4, the Devanagari rule should be dropped. Pronounciation should be fixed in Bolna's pronounciation dictionary instead. Acknowledgements should be varied, and a custom response latency should be set.

Recording: call_03 (Drive)
