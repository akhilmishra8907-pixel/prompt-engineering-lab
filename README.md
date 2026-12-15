# Prompt Engineering Lab

**EdVyro Generative AI Virtual Internship – Task 02**

This project tests how prompt design changes the quality of AI output. I picked three jobs, wrote a first prompt for each, improved it twice, ran every version on five test inputs, scored the outputs with a simple rubric, and compared the results.

- **AI tool used:** Claude
- **Jobs tested:** (1) Summarise a text, (2) Turn messy text into JSON fields, (3) Write a polite email
- **Versions per job:** v1 (basic), v2 (role + steps + rules), v3 (v2 + example + strict output format)
- **Test inputs per job:** 5

---

## Prompt patterns used

| Pattern | What it does | Added in |
|---|---|---|
| Clear instruction | Says exactly what to do | v1 |
| Role | Tells the AI who it is ("You are a careful editor") | v2 |
| Steps and rules | Limits length, tone, fields, missing-data handling | v2 |
| Example | Shows one sample of the expected output | v3 |
| Output format | Fixes the exact shape of the answer | v3 |

## Scoring rubric (out of 10 per output)

| Criteria | Marks |
|---|---|
| Accuracy: facts, names, numbers and dates are correct and nothing is invented | 4 |
| Follows instructions: length, format and rules are followed | 3 |
| Clarity and usefulness: easy to read and ready to use without editing | 3 |

---

# Job 1: Summarise a text

### Prompts

**v1 (basic)**
```
Summarise this text: {text}
```

**v2 (role + rules)**
```
You are a careful news editor. Summarise the text below in exactly 2 sentences.
Use plain language. Keep all important names, numbers and dates. Do not add
anything that is not in the text.

Text: {text}
```

**v3 (v2 + example + output format)**
```
You are a careful news editor. Summarise the text below.
Rules: exactly 2 sentences, plain language, keep all important names, numbers
and dates, add nothing that is not in the text.

Return in this format only:
Summary: <2 sentences>
Key fact: <one short line with the single most important fact>

Example
Text: The library will stay closed on 5 March for cleaning. Books can be returned in the drop box.
Summary: The library will be closed on 5 March for cleaning. Books can still be returned in the drop box.
Key fact: Library closed on 5 March.

Text: {text}
```

### Test inputs

| # | Text |
|---|---|
| S1 | The annual college fest Tarang, earlier planned for 10 January, has been moved to 24 January because the main auditorium will be under repair. Registration will now close on 18 January instead of 5 January. Students who already registered do not need to register again. Event timings will be shared by the cultural committee next week. |
| S2 | Electric scooter sales in India rose 38% in November compared with last year, with 94,000 units sold, according to industry data. Ola, TVS and Ather together held about 70% of the market. Analysts credit lower battery prices and new city-level subsidies, but warn that charging infrastructure is still limited outside metros. |
| S3 | I bought these earbuds two weeks ago for ₹1,999. Sound is clear and bass is decent, and the battery easily lasts a full day. However, the left earbud disconnected twice during calls and the case feels cheap. For the price they are good, but I would not buy them for office calls. |
| S4 | Rahul: Can we move the project demo from Friday to Monday? Meera: Monday works for me but Dr. Singh is away until Tuesday. Rahul: Then let's keep Friday but present at 3 pm instead of 11 am. Meera: Agreed. I will update the slides by Thursday night. |
| S5 | Heavy monsoon rains in Maharashtra last month damaged tomato crops across Nashik and Pune districts, cutting supply by nearly 40%. Wholesale tomato prices rose from ₹20 to ₹55 per kg within three weeks. The state government has said it will bring tomatoes from neighbouring states, but traders expect prices to stay high until the next harvest in January. |

### Outputs

<details>
<summary><b>S1: Tarang fest</b></summary>

**v1:** The annual college fest Tarang has been moved from 10 January to 24 January because of auditorium repairs. Registration now closes on 18 January, existing registrations stay valid, and the cultural committee will share timings next week.

**v2:** College fest Tarang is moved from 10 January to 24 January due to auditorium repairs. Registration now closes on 18 January, already registered students need not re-register, and timings will be shared next week.

**v3:**
Summary: Tarang has been postponed from 10 to 24 January because the auditorium is under repair, and registration now closes on 18 January. Students who already registered do not need to register again.
Key fact: New fest date is 24 January.
</details>

<details>
<summary><b>S2: Electric scooters</b></summary>

**v1:** Electric scooter sales in India grew strongly in November, with Ola, TVS and Ather leading the market. The growth is driven by cheaper batteries and subsidies, though charging infrastructure remains a challenge outside big cities.

**v2:** Electric scooter sales in India rose 38% in November to 94,000 units, with Ola, TVS and Ather holding about 70% of the market. Growth is credited to cheaper batteries and city subsidies, but charging infrastructure outside metros remains limited.

**v3:**
Summary: E-scooter sales in India jumped 38% in November to 94,000 units, led by Ola, TVS and Ather with about 70% share. Cheaper batteries and city subsidies drove the growth, but charging outside metros is limited.
Key fact: 94,000 units sold, up 38%.
</details>

<details>
<summary><b>S3: Earbuds review</b></summary>

**v1:** The reviewer finds the earbuds good value at ₹1,999, with clear sound and day-long battery, but notes connection issues on calls and a cheap case, so they would not recommend them for office calls.

**v2:** The ₹1,999 earbuds offer clear sound, decent bass and all-day battery. However, the left earbud disconnected twice during calls and the case feels cheap, so the reviewer would not use them for office calls.

**v3:**
Summary: The ₹1,999 earbuds have clear sound, decent bass and all-day battery. The left earbud disconnected twice during calls and the case feels cheap, so they are not suitable for office calls.
Key fact: Good for music at ₹1,999, unreliable for calls.
</details>

<details>
<summary><b>S4: Project demo chat</b></summary>

**v1:** Rahul and Meera discussed moving the project demo. Since Dr. Singh is away until Tuesday, they decided to keep it on Friday but shift it to 3 pm. Meera will update the slides by Thursday night.

**v2:** The demo stays on Friday but moves from 11 am to 3 pm because Dr. Singh is away until Tuesday. Meera will update the slides by Thursday night.

**v3:**
Summary: The project demo stays on Friday but moves from 11 am to 3 pm because Dr. Singh is away until Tuesday. Meera will update the slides by Thursday night.
Key fact: Demo on Friday at 3 pm; slides due Thursday night.
</details>

<details>
<summary><b>S5: Tomato prices</b></summary>

**v1:** Heavy monsoon rains damaged tomato crops in Maharashtra, pushing prices up sharply. The government plans to import tomatoes from other states, but prices may remain high until January.

**v2:** Monsoon rains damaged tomato crops in Nashik and Pune, cutting supply by about 40% and raising wholesale prices from ₹20 to ₹55 per kg in three weeks. The government will bring tomatoes from neighbouring states, but prices are expected to stay high until the January harvest.

**v3:**
Summary: Monsoon rains damaged tomato crops in Nashik and Pune, cutting supply by nearly 40% and lifting wholesale prices from ₹20 to ₹55 per kg in three weeks. The government will bring tomatoes from neighbouring states, but prices may stay high until the January harvest.
Key fact: Tomato price rose from ₹20 to ₹55 per kg.
</details>

### Scores (out of 10)

| Input | v1 | v2 | v3 | Notes |
|---|---|---|---|---|
| S1 | 8 | 9 | 10 | v1 is accurate but ignores structure; v3 adds the key fact line |
| S2 | 6 | 9 | 9 | v1 dropped 38%, 94,000 and 70% |
| S3 | 8 | 9 | 9 | v1 used one long sentence |
| S4 | 8 | 9 | 10 | v1 is fine but wordy |
| S5 | 6 | 9 | 10 | v1 lost all numbers and said "import" instead of "bring from neighbouring states" |
| **Average** | **7.2** | **9.0** | **9.8** | **Winner: v3** |

**Why v3 won:** The "keep all numbers and dates" rule fixed the biggest v1 problem (lost facts), and the fixed format with an example made every answer look the same and easy to scan.

---

# Job 2: Turn messy text into JSON fields

### Prompts

**v1 (basic)**
```
Extract the name, phone number, city and order from this text as JSON: {text}
```

**v2 (role + fixed keys + rules)**
```
You are a data entry assistant. Extract details from the customer message and
return JSON with exactly these keys: name, phone, city, item, quantity.
Rules:
- phone must contain digits only (no spaces or dashes)
- quantity must be a number
- if a detail is missing, use null
- do not guess

Message: {text}
```

**v3 (v2 + example + strict format)**
```
You are a data entry assistant. Extract details from the customer message.
Return ONLY valid JSON. No explanation, no markdown, no extra text.

Schema:
{"name": string|null, "phone": string|null, "city": string|null,
 "items": [{"item": string, "quantity": number}]}

Rules:
- phone: digits only
- if a detail is missing, use null
- if there are several items, add one object per item
- do not guess

Example
Message: this is kiran from surat, call 90000 12345, need 4 bottles
Output: {"name":"Kiran","phone":"9000012345","city":"Surat","items":[{"item":"bottle","quantity":4}]}

Message: {text}
Output:
```

### Test inputs

| # | Message |
|---|---|
| E1 | hi bhai mera naam rohit sharma hai, 9876543210 pe call karna, pune se hu, 2 t-shirt chahiye size L |
| E2 | Priya here from Jaipur... need 5 notebooks, whatsapp me on 98290 11223 |
| E3 | order: 3 mouse, ph 9123456780, name - Aman Verma, delivery Lucknow |
| E4 | Sneha K. (Mumbai) wants 1 backpack, no phone given |
| E5 | this is farhan, bengaluru, call 8099912345, wants 10 pens and 2 files |

### Outputs

<details>
<summary><b>E1</b></summary>

**v1:**
Here is the extracted information:
```json
{"name": "Rohit Sharma", "phone": "9876543210", "city": "Pune", "order": "2 t-shirts, size L"}
```

**v2:**
```json
{"name": "Rohit Sharma", "phone": "9876543210", "city": "Pune", "item": "t-shirt", "quantity": 2}
```

**v3:**
```json
{"name":"Rohit Sharma","phone":"9876543210","city":"Pune","items":[{"item":"t-shirt (size L)","quantity":2}]}
```
</details>

<details>
<summary><b>E2</b></summary>

**v1:**
```json
{"name": "Priya", "phone": "98290 11223", "city": "Jaipur", "order": "5 notebooks"}
```

**v2:**
```json
{"name": "Priya", "phone": "9829011223", "city": "Jaipur", "item": "notebook", "quantity": 5}
```

**v3:**
```json
{"name":"Priya","phone":"9829011223","city":"Jaipur","items":[{"item":"notebook","quantity":5}]}
```
</details>

<details>
<summary><b>E3</b></summary>

**v1:**
Here's the JSON:
```json
{"name": "Aman Verma", "phone": "9123456780", "city": "Lucknow", "order": "3 mouse"}
```

**v2:**
```json
{"name": "Aman Verma", "phone": "9123456780", "city": "Lucknow", "item": "mouse", "quantity": 3}
```

**v3:**
```json
{"name":"Aman Verma","phone":"9123456780","city":"Lucknow","items":[{"item":"mouse","quantity":3}]}
```
</details>

<details>
<summary><b>E4</b></summary>

**v1:**
```json
{"name": "Sneha K.", "phone": "Not given", "city": "Mumbai", "order": "1 backpack"}
```

**v2:**
```json
{"name": "Sneha K.", "phone": null, "city": "Mumbai", "item": "backpack", "quantity": 1}
```

**v3:**
```json
{"name":"Sneha K.","phone":null,"city":"Mumbai","items":[{"item":"backpack","quantity":1}]}
```
</details>

<details>
<summary><b>E5</b></summary>

**v1:**
```json
{"name": "Farhan", "phone": "8099912345", "city": "Bengaluru", "order": "10 pens and 2 files"}
```

**v2:**
```json
{"name": "Farhan", "phone": "8099912345", "city": "Bengaluru", "item": "pens, files", "quantity": "10, 2"}
```

**v3:**
```json
{"name":"Farhan","phone":"8099912345","city":"Bengaluru","items":[{"item":"pen","quantity":10},{"item":"file","quantity":2}]}
```
</details>

### Scores (out of 10)

| Input | v1 | v2 | v3 | Notes |
|---|---|---|---|---|
| E1 | 6 | 8 | 9 | v1 puts the order in one text field; v2 lost "size L"; v3 kept it but inside the item name |
| E2 | 6 | 9 | 10 | v1 kept a space in the phone number |
| E3 | 7 | 9 | 10 | v1 added an explanation sentence outside the JSON |
| E4 | 5 | 9 | 10 | v1 wrote "Not given" instead of null, which breaks data checks |
| E5 | 6 | 5 | 10 | v2 could not handle two items with single `item`/`quantity` fields |
| **Average** | **6.0** | **8.0** | **9.8** | **Winner: v3** |

**Why v3 won:** Fixed keys and `null` rules made the data clean. E5 showed a flaw in v2's schema (one item only), and v3 fixed it with an `items` list plus an example. "Return ONLY valid JSON" removed the extra sentences that would break a parser.

---

# Job 3: Write a polite email

### Prompts

**v1 (basic)**
```
Write a polite email for this situation: {situation}
```

**v2 (role + structure + rules)**
```
You are a student writing a professional email. Write a polite email for the
situation below.
Structure: Subject line, greeting, 2 to 3 short paragraphs (reason, specific
request, thanks), closing.
Rules: under 120 words, simple English, use [placeholders] for details I have
not given, include the specific thing being asked for.

Situation: {situation}
```

**v3 (v2 + tone checklist + clear next step)**
```
You are a student writing a professional email. Write a polite email for the
situation below.

Structure:
Subject: <specific, includes the topic>
Greeting
Paragraph 1: reason in one or two sentences
Paragraph 2: the exact request, with a date or next step the reader can act on
Paragraph 3: one line of thanks
Closing and [Your Name]

Rules: under 120 words, simple warm English, no excuses or over-apologising,
use [placeholders] for missing details, make it easy for the reader to say yes.
If the reader is a friend, keep it casual and warm.

Example subject line: "Request for 2-Day Extension – DBMS Assignment – [Your Name]"

Situation: {situation}
```

### Test situations

| # | Situation |
|---|---|
| M1 | Ask my professor for a 2-day extension on the DBMS assignment because of my sister's wedding. |
| M2 | Tell my landlord the wifi has not worked for 3 days and ask him to get it fixed. |
| M3 | Politely decline my friend's invitation to a Goa trip because I have exams. |
| M4 | Ask HR for my internship completion letter. |
| M5 | Tell the shop that the phone cover I received is damaged and ask for a replacement. |

### Outputs

<details>
<summary><b>M1: Extension request</b></summary>

**v1:**
Subject: Request for Extension

Dear Professor,

I hope this email finds you well. I am writing to request an extension on the assignment as I have a family function. I would be very grateful if you could consider my request. Thank you for your time and understanding.

Regards,
Student

**v2:**
Subject: Request for 2-Day Extension – DBMS Assignment

Dear Professor [Name],

I am writing to request a 2-day extension for the DBMS assignment due on [date]. My sister's wedding falls on [dates], and I will be travelling and unable to finish it on time.

I have already completed [part done] and can submit the full assignment by [new date].

Thank you for considering my request.

Sincerely,
[Your Name], [Roll No.]

**v3:**
Subject: Request for 2-Day Extension – DBMS Assignment – [Your Name]

Dear Professor [Name],

My sister's wedding is on [dates], and I will be travelling during the days I planned to finish the DBMS assignment due on [date].

Could I please submit it by [new date], two days later? I have already completed [part done] and can share my progress if helpful.

Thank you for your time and understanding.

Best regards,
[Your Name], [Roll No.]
</details>

<details>
<summary><b>M2: Wifi complaint</b></summary>

**v1:**
Subject: Wifi Issue

Hello Sir,

I hope you are doing well. The wifi in my room is not working. Please get it fixed as soon as possible. Thank you very much.

Regards

**v2:**
Subject: Wifi Not Working for 3 Days – Room [Number]

Dear [Landlord's Name],

The wifi in my room [number] has not been working for the last 3 days. I have tried restarting the router, but it did not help.

Could you please arrange for it to be repaired by [date]? It is affecting my online classes.

Thank you for your help.

Regards,
[Your Name]

**v3:**
Subject: Wifi Not Working Since [Date] – Room [Number]

Dear [Landlord's Name],

The wifi in room [number] has been down for 3 days, even after I restarted the router.

Could you please send a technician by [day]? I am usually at home after [time] and can let them in.

Thank you for your help.

Warm regards,
[Your Name]
</details>

<details>
<summary><b>M3: Declining Goa trip</b></summary>

**v1:**
Hi Aman,

Thank you so much for inviting me! Unfortunately I won't be able to come because of my exams. I hope you all have a great time.

Best wishes

**v2:**
Subject: Re: Goa Trip

Hi [Friend's Name],

Thanks for inviting me to Goa, it sounds like a great plan! Unfortunately I can't join because my exams start on [date] and I need to prepare.

I hope you all have an amazing time. Let's plan something after exams!

Cheers,
[Your Name]

**v3:**
Subject: Re: Goa Trip – Thanks for the invite!

Hi [Friend's Name],

Thanks so much for inviting me, I really wish I could come! My exams start on [date], so I need to stay back and study.

Please send lots of photos, and let's plan a weekend trip once the exams are over. Have an amazing time!

Cheers,
[Your Name]
</details>

<details>
<summary><b>M4: Completion letter</b></summary>

**v1:**
Subject: Request for Letter

Dear Sir/Madam,

I have completed my internship. Kindly provide me the completion letter at the earliest.

Thank you.

**v2:**
Subject: Request for Internship Completion Letter – [Your Name]

Dear [HR Name],

I completed my internship as [role] in the [department] team from [start date] to [end date].

I would be grateful if you could issue my internship completion letter. Please let me know if you need any documents from my side.

Thank you.

Sincerely,
[Your Name]

**v3:**
Subject: Internship Completion Letter Request – [Your Name], [Role]

Dear [HR Name],

I completed my internship as [role] in the [department] team from [start date] to [end date].

Could you please share my internship completion letter by [date]? I need it for [college submission / job application]. Please tell me if any documents are required from my side.

Thank you for your support.

Best regards,
[Your Name]
</details>

<details>
<summary><b>M5: Damaged phone cover</b></summary>

**v1:**
Subject: Complaint

Dear Sir,

I received a damaged phone cover. I am very disappointed with your service. Please replace it immediately.

Regards

**v2:**
Subject: Damaged Item Received – Order #[Order ID]

Dear [Shop Name] Team,

I received my order #[Order ID] on [date], but the phone cover for [phone model] has a crack at the corner. I have attached photos.

Could you please send a replacement? Thank you for your help.

Regards,
[Your Name]

**v3:**
Subject: Damaged Phone Cover – Replacement Request – Order #[Order ID]

Dear [Shop Name] Team,

My order #[Order ID] arrived on [date], but the phone cover for [phone model] is cracked at the corner. I have attached photos.

Could you please send a replacement, or a refund if the item is out of stock? I am happy to return the damaged piece.

Thank you for your help.

Regards,
[Your Name]
</details>

### Scores (out of 10)

| Situation | v1 | v2 | v3 | Notes |
|---|---|---|---|---|
| M1 | 5 | 8 | 9 | v1 never says how many days or which assignment |
| M2 | 5 | 8 | 9 | v1 misses "3 days"; v3 gives a clear next step |
| M3 | 6 | 8 | 9 | v1 is fine but has no subject; v3 sounds warmer |
| M4 | 5 | 8 | 9 | v3 adds a deadline and the reason |
| M5 | 5 | 8 | 9 | v1 sounds rude and has no order details; v3 offers a refund option |
| **Average** | **5.2** | **8.0** | **9.0** | **Winner: v3** |

**Why v3 won:** v1 was polite but vague, with no subject details, dates or exact request. v2's structure and placeholders fixed that. v3's "make it easy to say yes" rule added a concrete next step (new date, technician visit, refund option) that makes the email easier to act on.

---

# Final Results

| Job | v1 (basic) | v2 (role + rules) | v3 (+ example + format) | Winner |
|---|---|---|---|---|
| Summarise a text | 7.2 | 9.0 | 9.8 | v3 |
| Messy text → JSON | 6.0 | 8.0 | 9.8 | v3 |
| Polite email | 5.2 | 8.0 | 9.0 | v3 |
| **Overall average** | **6.1** | **8.3** | **9.5** | **v3** |

## What I learned

1. **Vague prompts lose facts.** "Summarise this" dropped numbers and dates. Adding "keep all names, numbers and dates" fixed it.
2. **Fixed output format makes AI output usable.** For JSON, key names, `null` rules and "return ONLY JSON" matter more than anything else.
3. **One example is powerful.** It showed the exact shape of the answer without long explanation.
4. **Test on several inputs.** E5 (two items) looked fine in my head but broke the v2 schema. Testing on more inputs found the problem.
5. **Test prompts like code.** Change one thing at a time, run the same inputs, score, compare.

## Limitations

- Each prompt version was run once per input, so results can vary slightly if repeated.
- The rubric is simple and was applied by one person (me), so scores are a judgement, not a measurement.
- Only 5 inputs per job; more inputs would give stronger evidence.

## Repository contents

- `README.md`: prompts, test inputs, outputs, scores and results table (this file)
