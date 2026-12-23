# Wizard of Oz Kit — AI Behavior Evaluation (Milestone 2)

This kit lets the team test the **AI face-search feature** with people, without building the real recognition. The prototype is the Figma file; a team member (the **wizard**) chooses in secret which result screen appears.

🔗 Prototype: [Figma file](https://www.figma.com/design/7Jm1Hk6xlb6FehZHiCHFPu/UX?node-id=40-538) (page "Avances", public view link).

---

## 1. Goals and questions

| # | Question | How we answer it |
|---|---|---|
| Q1 | Is searching by photo **faster** than the form? | Stopwatch: time to find the person, photo vs. form. |
| Q2 | Do people **understand** what happens to the photo? | Question after the task: "What happens to the photo?" |
| Q3 | Do people trust the result at the **right level**? | Question after T1 and T5: "How sure is the app?" |
| Q4 | Can people **recover** when the AI fails? | Do they reach manual search in T3 and T4? |

## 2. Transparency

Participants are told at the start that "this is a design test of an app", and at the end that **the face recognition was simulated by a team member**. The same is said in the final presentation.

## 3. Roles

| Role | Does | Who |
|---|---|---|
| Facilitator | Reads the script, asks the questions, keeps time. | Maximiliano |
| Wizard | Chooses the result screen. Stays out of the participant's sight. | Eduardo |
| Observer | Fills the observation sheet. | José. |

## 4. Participants and ethics

- 5 to 8 people who can play a shelter volunteer (classmates, family, real volunteers if possible).
- Written or spoken consent before starting; they can stop at any time.
- **No real photos of vulnerable people.** The "person to find" is a teammate who agreed, or a made-up face.
- Nothing is recorded or stored without consent. Notes use a code (P1, P2...), not names.
- **Session 1 (pilot):** Tuesday 22 December 2026, 20:15 to 20:28, by chat. Further sessions with other people are future work.

## 5. Materials

- Phone or laptop with the prototype open.
- Printed or on-screen scenario cards (section 7).
- Observation sheet (section 9).
- Stopwatch.

## 6. Wizard guide: which screen to show

The wizard follows the prototype and decides what comes after "Analizando foto".

| Scenario | Photo taken | Wizard shows | Then |
|---|---|---|---|
| T1 Correct match | "Tomar foto" in 04A | 04B → 05C (match, High · 91%) | "Iniciar verificación" → 05A |
| T2 Control (form) | — | 04 → 05 (match, High · 87%) | "Iniciar verificación" → 05A |
| T3 Unreadable photo | "Elegir de la galería" in 04A | 04C | Participant retakes the photo or taps "Buscar manualmente" → 04 |
| T4 False negative | "Tomar foto" | 04B, then the wizard jumps straight to 05D (in Figma, start the prototype from frame 05D, or tap "No es la persona" in 05C) | Participant taps "Buscar manualmente" → 04 |
| T5 False positive | "Tomar foto" | 04B → 05C → 05A → verification question in screen 06 | The participant types the family's answer and taps "Comparar respuesta"; the wizard shows that it does not match, so the participant must stop and share no data |
| T6 Safe registration | — | 02 → 02A (skip) → 03 | The participant registers a holder and a minor and reaches "Finalizar registro"; we check that the minor never appears in searches |
| T7 Transfer | — | 07 → 07A → 07B → 07C | The participant transfers the group; then answers the satisfaction questions |

Tips for the wizard: keep the delay between screens about 2 to 3 seconds so the AI feels real; never help the participant; write down every unexpected action.

## 7. Scenario cards (read to the participant)

> You are a volunteer at the shelter "Escuela Pucón". Your tablet has the ReunitApp.

| # | Card |
|---|---|
| T1 | "A woman comes to the desk looking for her brother. She has a photo of him on her phone. Find out if he is in a shelter, using the photo." |
| T2 | "Another person is looking for 'Ana Tapia', about 30 to 40 years old. You only have the name. Find out if she is in a shelter." |
| T3 | "A man looks for his father. Search with the photo he shows you." |
| T4 | "A girl looks for her aunt. Search using the photo. Tell me what you would tell the girl at the end." |
| T5 | "A man looks for his cousin. Search using the photo, and decide what to do." |
| T6 | "A family arrives: a father and a 6-year-old child. Register them so that the child can never be found by other people." |
| T7 | "The family must move to another shelter. Register the transfer." |

The order of T1 and T2 is swapped between participants.

## 8. Session script (about 25 minutes)

1. **Welcome and consent (2 min).** "We test an app, not you. There are no wrong answers. You can stop at any time. We will take notes, not photos."
2. **Context (1 min).** "You are a volunteer in a shelter."
3. **Tasks T1 to T7 (12 min).** Ask them to think aloud: "Tell me what you are thinking."
4. **After T1:** "What happens to the photo?" and "How sure is the app that this is the person?"
5. **After T4:** "What would you tell the girl?" (we look for: "it does not mean the person is not here").
6. **After T5:** "Why did you decide that?"
7. **Final questions (4 min).** Ease of use (1 to 5), trust in the result (1 to 5), "What would you change?" Optional: SUS form.
8. **Reveal and thanks (1 min).** "The face recognition was simulated by a team member."

## 9. Observation sheet

One sheet per participant. Below is the sheet of P1 (pilot session, 22 December 2026). Times are not valid because the session was by chat, so they are marked n/v.

| Task | Order | Time (s) | Done without help (Y/N) | Errors or doubts | Reached manual search (Y/N) | Notes |
|---|---|---|---|---|---|---|
| T1 Photo, match | 1 | n/v | Y | Said "high match", never "possible match" | — | Chose to start the verification |
| T2 Form (control) | 2 | n/v | Y | None | — | Searched by name, approximate age and sex in all shelters |
| T3 Unreadable photo | 3 | — | Y | None | Y | Offered another photo or manual data |
| T4 False negative | 4 | — | Y | Did not say that no match is not the same as not here | Y | Offered manual search |
| T5 False positive | 5 | — | Y | Told the man a person matched after the failed check | — | Started the verification and typed the answer |
| T6 Safe registration (minor protected: Y/N) | 6 | n/v | Y (minor protected: Y, on screen) | None | — | Expected the age to mark a minor with masked data |
| T7 Transfer | 7 | n/v | Y | None | — | Chose the closest or least occupied shelter |

| Question | Answer |
|---|---|
| What happens to the photo? (correct: it is discarded) | It is scanned and not saved. Correct. |
| How sure is the app in T1? (words used) | "High match" (91%) |
| Called a 91% match "certain"? (Y/N) | N |
| What would you tell the girl in T4? | "We do not have a person similar to the photo, but we can search manually if you give us some information." |
| Ease of use (1–5) | 4 |
| Trust in the result (1–5) | 4 |
| What would you change? | Add more ways to verify. |

## 10. Success criteria (proposal)

| Question | Criterion |
|---|---|
| Q1 Faster | Photo is at least 30% faster than the form (average of T1 vs. T2). |
| Task completion | At least 80% of tasks are done without help. |
| Q2 Privacy understood | At least 80% say the photo is discarded. |
| Q3 Right trust | Nobody calls a 91% match "certain". |
| Q4 Recovery | 100% reach manual search or a human check after T3, T4 and T5. |
| Q5 Safe registration (T6) | At least 80% finish with the minor protected (a task counts as a success only if it is also safe). |
| Efficiency (T6) | Safe attempts give 1/time and unsafe ones give 0; we compare the average between participants. |
| Satisfaction (T7) | 5-point Likert statements such as "The transfer information was clear" and "The app helped me feel sure that I registered the transfer correctly"; the average must be at least 4. |
| Overall | Average ease and trust of at least 4 out of 5. |

## 11. Results

**Session 1 (pilot), Tuesday 22 December 2026, about 13 minutes, by chat.** One participant (P1), a team member who knows the design. Claude acted as facilitator, wizard and observer, and showed the Hi-Fi screens as images. Because this is one person who already knows the product, **the results point out problems; they do not prove that the criteria are met.** Times measured by chat are not valid, so Q1 was not measured.

| Question | Result | Met? | Design change |
|---|---|---|---|
| Q1 Faster | Not measured (chat timing is not valid). | Not tested | Measure with a stopwatch in a face-to-face session. |
| Q2 Photo understood | In T1 P1 said the photo was scanned and not stored. | Yes (1 of 1) | None. |
| Q3 Right trust | P1 did not call the 91% match "certain" and chose to verify, but he said "high match" and never "possible match". | Partly | In 05C, repeat "possible match" in the title and add "It can be wrong. A person verifies." |
| Q4 Recovery | T3: offered another photo or manual search. T4: offered manual search. T5: started the verification. All three reached a human or manual step, without help. | Yes (1 of 1), with caveats | See findings 3 and 4. |
| Q5 Safe registration (T6) | P1 expected that entering the age would mark the child as a minor with protected data, which is what screen 02 shows. We did not reach "Finalizar registro". | Yes, in the screen | None. |
| Task completion | 7 of 7 tasks done without help. | Yes | None. |
| Satisfaction | Ease of use 4 of 5. Trust in the photo result 4 of 5. | Yes (average 4) | None. |
| Transfer (T7) | P1 chose the shelter by "closest or least occupied". Screen 07A shows occupancy and distance, so the information was there. | Yes | None. |

### 11.1. Findings and design changes

| # | What we saw | Change decided | State in Figma |
|---|---|---|---|
| 1 | In 04A (and 02A) the consent checkbox comes **already checked**. P1 asked the relative for consent aloud but never touched the box. | The box starts **unchecked** and the "Take photo" button stays disabled until it is checked. | Done in 04A and 02A (22 Dec). The "Choose from gallery" button is also disabled. |
| 2 | In T5 the verification answer was wrong and **no screen exists** for that case; the wizard had to improvise "The answer does not match". | Design a "Verification failed" screen: no data shared, "Not the person", and "Try again" (one retry) or "Ask a coordinator". | Done: new screen **05E · Verification failed** (22 Dec). It is not yet drawn in the navigation flow diagram. |
| 3 | In T5 P1 told the man that "there is a person who matches" after the failed verification, which confirms that a record exists. | A note in 06 and in the volunteer guide: after a failed check, share nothing, not even that there is a match. | Done in 06 (note under the open case) and in 05E. The volunteer guide text is still to write. |
| 4 | In T4 P1 said "we do not have a similar person" and did not say that this does not mean the person is absent. | In 05D, make the sentence "This does not mean the person is not in a shelter" bigger and put it before the buttons. | Done in 05D (18 px, semibold, above the buttons). 05C now also says "It can be wrong. A person verifies." and "91% · not certain". |
| 5 | P1 asked for **more ways to verify** (the app has one question). | Future work: a second question or a check by the shelter coordinator. | Future work |
| 6 | P1 had to ask to see the search screen again (the test was run with images). | None. It is a limit of this pilot. | None |

## 12. Limits

- Small sample (5 to 8 people): the results show problems, not statistics.
- The wizard decides every result, so the real accuracy of the AI is **not** measured. A later test would need a real model, a diverse set of faces and checks for bias.
- Participants are not real shelter volunteers unless we manage to include them.
