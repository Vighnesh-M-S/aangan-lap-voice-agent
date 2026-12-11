# Bolna Agent Configuration

## LLM
| Setting | Value |
|---|---|
| Provider | OpenAI |
| Model | gpt-4.1 |
| Max tokens per output | _TBD_ |
| Temperature | _TBD_ |
| Knowledge Base | None |

## Language
| Setting | Value |
|---|---|
| Default language | Hindi |

## Voice (TTS)
| Setting | Value |
|---|---|
| Provider | ElevenLabs |
| Model | Eleven Turbo v2.5 |
| Voice | Sia – Engaging & Natural Hinglish Sales |
| Pronunciation | Hindi |

## Transcription (STT)
| Setting | Value |
|---|---|
| Provider | Deepgram |
| Model | nova-3 |

## Engine
| Setting | Value |
|---|---|
| Response latency | Custom: Endpointing 250 ms, Linear Delay 400 ms |
| Hangup using a prompt | ON (own completion conditions, see prompt file) |
| Final call message | Aapke samay ke liye dhanyavaad, aapka din shubh ho. |

## Pronunciation dictionary (Hindi)
Romanized Hindi words mapped to Devanagari so the voice says them correctly: samajh, chahenge, chahiye, Aangan, pachattar, pachaas, lakh, crore, achha, theek, badhiya, shukriya, dhanyavaad, bataiye, batayenge, karenge, kijiye, zaroor, jaldi, gayi, hai, hain.

## Changes after testing
- Response latency: "Polite" preset → Custom (250 / 400). Polite waited too long after every reply (call 03).
- Added the pronunciation dictionary after "samajh", "chahenge" and "hai" were mispronounced (calls 02-06).
