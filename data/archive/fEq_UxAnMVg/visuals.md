# On-screen visuals — Voice AI is getting too good

<https://www.youtube.com/watch?v=fEq_UxAnMVg>

_Slides, charts, and diagrams read from the video by Claude vision. Text is transcribed from the screen and may contain OCR errors; not on-screen visuals are omitted._

## 1. [00:02] Title slide for Voice AI with animated sound wave icon

VOICE AI

## 2. [02:27] Statistics on unanswered business calls with percentages and business impact data

ALMOST HALF OF BUSINESS CALLS GO UNANSWERED; 44% of business calls went unanswered; Invoca, 70M+ calls, 2026, Only 56% reached a person; HOME SERVICES - ABOUT A COIN FLIP - Plumbing and HVAC calls; 78% - GAVE UP ON A BUSINESS; 78% have given up on a business after a missed call; Callers don't leave a voicemail. They call the next business.

## 3. [13:44] Overview of Google's voice AI models with capabilities and features

GOOGLE'S VOICE MODELS; VOICE IN, VOICE OUT - GEMINI 3.8 LIVE - Does tasks while it talks, Sees through a camera or shared screen, 97 languages, Extended Thinking version for multi-step requests; LISTENS ONLY - GEMINI 3.5 TRANSCRIBE - Speech to text, Captions, meeting notes, sales call reviews, Up to 1,000 custom words; 70+ LANGUAGES - GEMINI 3.5 LIVE TRANSLATE - Each person speaks and hears their own language; SPEAKS ONLY - Gemini 3.8 Flash TTS / Flash-Lite TTS - Reads text aloud, You direct the delivery, like an actor

## 4. [15:55] Instructions for building a no-code voice AI agent in Google AI Studio

BUILD 1: NO CODE, IN GOOGLE AI STUDIO; Open AI Studio. Go to the Live tab. Choose Gemini 3.8 Live.; EXAMPLE - SYSTEM INSTRUCTION - Isenberg Heating and Cooling - Order from Google's own guide; PART 1 - WHO IT IS - After-hours receptionist. Warm, quick, calm.; PART 2 - HOW IT BEHAVES - One or two sentences at a time. One question at a time. Collect name, address and problem.; PART 3 - WHAT IT MUST NEVER DO - Never quote a price. If someone smells gas, tell them to leave the house and call the gas company.

## 5. [18:00] Process diagram for building an agent that works while talking

BUILD 2: AN AGENT THAT WORKS WHILE IT TALKS; STEP 1 - ADD GOOGLE'S SKILL - Give it to your coding agent first; STEP 2 - ASK IN PLAIN ENGLISH - A Gemini 3.8 Live agent that books once it has a name, address and time; DURING THE CALL - 'Can someone come tomorrow at nine?'; CALLER → AGENT (Gemini 3.8 Live) → ABILITY (book appointment) → CALENDAR; 'Let me check the schedule.'; OLDER SYSTEMS WENT SILENT HERE - On a call, 1 second of silence feels like 10 minutes.; Work during the call is what a business pays for.

## 6. [20:22] List of free repositories and skills for building with Google AI

FREE REPOS AND SKILLS; GOOGLE - gemini-live-api-examples - Small working apps to copy, One runs from the command line, You talk to it.; GOOGLE - gemini-skills - Teaches your coding agent the Live API, One install command; LIVEKIT - livekit/agents - Open-source framework, Its own skill and a docs MCP; PIPECAT - GEMINI STARTERS - Phone bot, and a web bot that sees your screen, Demo line: 1-970-LIVE-API; All links are in the description.

## 7. [24:12] Decision model framework showing how AI analyzes calls in 10 seconds

Decision models: the answer is a number; 10 seconds of the call → Decision model (never says a word) → Emergency? 94%, Wants a human? 12%, Getting frustrated? 71%; Set the bar by the stakes: book at 70%, refund at 95%; Gemini Decisions API · Jey · OpenAI Decisions API · Hume

## 8. [25:31] Demo interface showing AI routing a phone call to the correct department

Which department should handle this phone call?; gemini-decision-1; audio/mp3 - 6.1s; I am not seeing; Billing Department; IT Department; Shipping Department; Sales Department

## 9. [28:42] Six key lessons for optimizing real voice agents

SIX LESSONS FROM REAL VOICE AGENTS; 01 - WRITE FOR THE EAR - Short sentences. One question at a time.; 02 - NEVER LEAVE SILENCE - 'Let me pull up the schedule.'; 03 - SPEAK FIRST - Open with a greeting. Have it ready before the call connects.; 04 - ADD CUSTOM WORDS - Street, product and staff names on day one. Stops 'Maple Street' turning into 'Maypole Street.'; 05 - READ DETAILS BACK - '9 o'clock tomorrow at 14 Maple Street. Am I getting that right?'; 06 - TEST IN REAL CONDITIONS - Call from a car or a busy kitchen. Noise can cut accuracy 30%+. Run 100 pretend calls overnight.
