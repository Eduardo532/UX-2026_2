# Heuristic and Accessibility Evaluation — ReunitApp (Milestone 2)

**Scope:** the full product (25 Hi-Fi screens, 390 × 1100), including the AI feature (photo search and facial identifier).
**Method:** expert review with Nielsen's 10 usability heuristics, and a WCAG 2.2 level AA check. Contrast ratios were **calculated** from the colors of the Figma design. Text sizes and component sizes were read from the Figma file.
**Severity scale (Nielsen):** 0 = not a problem · 1 = cosmetic · 2 = minor · 3 = major · 4 = catastrophe.

> Limits of this review: it was done on the design, not on a running app, and by the team (with AI help). It is not a test with users. The Wizard of Oz sessions ([wizard-of-oz.md](wizard-of-oz.md)) will confirm or correct these findings. Not done yet, and listed as future work: checking the contrast with a plugin (for example Stark) and testing a real app with a screen reader.

---

## 1. Classic heuristic evaluation (Nielsen)

| # | Heuristic | Rating | Evidence (what works) | Problem found | Severity | Proposed fix |
|---|---|---|---|---|---|---|
| H1 | Visibility of system status | Good | "En línea / Sin conexión" chip on every screen; "Paso X de 3" with a progress bar; analysis progress (68%) in 04B; "Por confirmar" state in transfers. | "Finalizar registro" goes straight to Home, with no confirmation that the record was saved or queued. | 2 | Add a short confirmation (saved / queued to send) after finishing. |
| H2 | Match between system and real world | Good | Plain Spanish: "posible coincidencia", "Albergues cercanos", "Lei el aviso en voz alta". | The word "identificador" can be technical for a volunteer. | 1 | Test the wording "código facial" or "código de la foto" in the Wizard of Oz. |
| H3 | User control and freedom | Good | Back arrow on screens, "Editar" and "Quitar" on members, "Cancelar" in 04B, "Omitir por ahora" in 02A, "Eliminar identificador" in 02B, "No es la persona" in 05C. | "Marcar como reunidos" has no confirmation or undo. | 2 | Ask for confirmation and offer undo for a few seconds. |
| H4 | Consistency and standards | Good | Same components (buttons, fields, cards, tab bar) on all screens; same color for states. | The offline registration keeps "Paso 2 de 2" while the online one has "Paso 3 de 3". | 2 | Explain it in the interface ("sin conexión: sin paso de identificador") or keep the same number of steps. |
| H5 | Error prevention | Very good | Minors are excluded from photos; full shelters cannot be chosen; the final button is disabled until the notice is accepted; consent checkbox before the camera. | A volunteer could take a photo of the wrong person. | 2 | Mitigated by "possible match" plus human verification (05A). Keep it. |
| H6 | Recognition rather than recall | Good | Persistent bottom bar with 5 sections and icon + text; recent searches in 04. | The bar labels are small (12 px). | 1 | See accessibility finding A4. |
| H7 | Flexibility and efficiency of use | Fair | Two ways to search (form and photo); "Register person" is one tap from Home. | No shortcut for experienced volunteers (for example, repeat a family). | 1 | Out of scope for now. List as future work. |
| H8 | Aesthetic and minimalist design | Fair | Spacing and one main action per screen. | 02, 03 and 04A are long and need scrolling; the privacy text is repeated in several places. | 1 | Accepted by the team (professor asked for more air). Shorten the repeated texts. |
| H9 | Help users recognize, diagnose and recover from errors | Good | Error screens explain what happened and offer a way out: 04C (unreadable photo), 05D (no match), 00A (wrong password), 01S (sync failure) and 02C (identifier not created). | Not tested with real users. | 1 | Check in the Wizard of Oz sessions. |
| H10 | Help and documentation | Weak | Short help texts inside screens. | No help or guide, but volunteers have little training. | 2 | Add a "How it works" help screen (3 steps) in Home. |

**Result:** 0 catastrophes, 0 major problems, 6 minor problems (severity 2), 4 cosmetic (severity 1).

---

## 2. Accessibility evaluation (WCAG 2.2 AA)

### 2.1 Contrast (calculated from the design colors)

| Pair | Ratio | Requirement | Result |
|---|---|---|---|
| Main text (#1A1D23) on white | 16.9 : 1 | 4.5 : 1 | Pass |
| Secondary text (#4B5563) on white | 7.6 : 1 | 4.5 : 1 | Pass |
| Secondary text on light gray / light blue cards | 6.5 – 6.9 : 1 | 4.5 : 1 | Pass |
| Blue text (#1B4F9C) on white | 7.9 : 1 | 4.5 : 1 | Pass |
| White text on blue button | 7.9 : 1 | 4.5 : 1 | Pass |
| White text on green button | 6.5 : 1 | 4.5 : 1 | Pass |
| Green text on green chip | 5.6 – 5.7 : 1 | 4.5 : 1 | Pass |
| Amber text (#8A4B00) on amber notice | 6.1 : 1 | 4.5 : 1 | Pass |
| Red text on red chip | 5.6 : 1 | 4.5 : 1 | Pass |
| Input field border before (#C9D1DC) on white | 1.5 : 1 | 3 : 1 (non-text, WCAG 1.4.11) | Failed (fixed) |
| **Input field border now (#6B7686) on white** | **4.6 : 1** | 3 : 1 | **Pass** |
| Blue borders (outline buttons) on white | 7.9 : 1 | 3 : 1 | Pass |
| Inactive progress segment on white | 1.5 : 1 | 3 : 1 | Fail (the text "Paso X de 3" gives the same information) |

### 2.2 Checklist

| # | Criterion | Result | Evidence and notes |
|---|---|---|---|
| A1 | 1.4.3 Text contrast | Pass | All text pairs are above 5.5 : 1. |
| A2 | 1.4.11 Non-text contrast | Pass (fixed) | Field borders were too light (1.5 : 1). They now use #6B7686 (about 4.6 : 1) in every field. |
| A3 | 1.4.1 Use of color | Pass | States always have text or an icon: "En línea" with a dot, "Reunido", "Lleno", "Alta · 91%". |
| A4 | 1.4.4 Resize text | Partial | The smallest text is 12 px (tab labels and captions, 120 uses). Use 12 px as a minimum and support the phone's text size setting. |
| A5 | 2.5.8 Target size (24 px) and good practice 44 px | Mostly pass | Buttons are 48 px high. Checkboxes and radios are drawn at 22 px: make the whole row tappable. |
| A6 | 3.3.2 Labels or instructions | Pass | Every field has a visible label; the placeholder is only an example. |
| A7 | 3.3.1 / 3.3.3 Error identification and suggestion | Partial | Photo errors (04C, 05D), wrong password (00A), sync failure (01S) and identifier failure (02C) are designed. |
| A8 | 1.3.1 / 4.1.2 Structure, names and roles for screen readers | Not evaluated | Figma does not carry them. For the AI screens we wrote the reading order and labels in section 2.4 below; the other screens stay as future work. |
| A9 | 1.4.12 Text spacing | Not tested | To test in the real app. |
| A10 | 3.1.1 Language of the page | Pass | Interface in Spanish. Set the language in the app. |
| A11 | Legibility of the typeface | Pass | Atkinson Hyperlegible Next, designed for low vision. |
| A12 | Cognitive load under stress | Pass | Registration is 3 short steps; one main action per screen; plain words. |
| A13 | Photo capture alternatives | Partial | There is a gallery option. Missing: voice or vibration guidance for people with low vision who take the photo. |
| A14 | Fairness of face recognition | Risk | People with burns, injuries, facial differences or covered faces (religious or medical) can fail the photo. This is why photo is never the only path: the manual form always works (04C, 05D). Test for bias with diverse faces before real use. |

### 2.3 Summary

- **Pass:** A1, A3, A6, A10, A11, A12. **Partial:** A4, A5, A7, A13. **Fail:** A2. **Not evaluated:** A8, A9. **Risk to monitor:** A14.
- The product was designed with accessibility in mind (strong text contrast, a legible typeface, states not based only on color, large buttons). The most important correction is the **border of the input fields**.

---

### 2.4 Screen-reader notes for the AI screens

Reading order and label for each element, so the developers can build the accessibility names.

| Screen | Reading order and labels |
|---|---|
| 02A Facial identifier (optional) | 1. Heading "Step 2 of 3, facial identifier (optional)". 2. Notice "We do not store photos". 3. Button "Take a face photo". 4. Checkbox "The person accepts that a facial identifier is created". 5. Button "Create identifier". 6. Button "Skip for now". |
| 02B Identifier created | 1. Heading "Identifier created". 2. Status "Original photo discarded". 3. Button "Continue with the registration". 4. Button "Delete identifier". |
| 04 Search person | 1. Heading "Search person". 2. Notice "Private search". 3. Fields name, approximate age, sex. 4. Segmented control "This shelter / All shelters". 5. Button "Search". 6. Button "Search by photo". 7. List "Recent searches". 8. Link "Clear search history". |
| 04A Search by photo | 1. Notice "We do not store photos". 2. Camera area "Frame the person's face". 3. Checkbox "The person accepts the use of the photo". 4. Button "Take photo". 5. Button "Choose from gallery". |
| 04B Analyzing photo | Live region: "Analyzing the photo, 68 percent" and each step announced when done. Button "Cancel". |
| 05C Result | 1. Heading "Possible match". 2. "Confidence level: high, 91 percent". 3. "Shelter: protected until verification". 4. Status "Photo discarded". 5. Button "Start verification". 6. Button "Not the person". |
| 05D No match | 1. Heading "No match by photo". 2. "This does not mean the person is not in a shelter". 3. Button "Search manually". 4. Button "Try another photo". |

## 3. Corrections to apply (priority order)

| Priority | Correction | Source |
|---|---|---|
| 1 | Darker border on input fields (at least 3 : 1). **Done.** | A2 |
| 2 | Design three error states: wrong password, failed sync, failed identifier. **Done** (00A, 01S, 02C). | H9, A7 |
| 3 | Confirmation after "Finalizar registro" and confirmation or undo for "Marcar como reunidos". | H1, H3 |
| 4 | Make the whole row tappable for checkboxes and radios. | A5 |
| 5 | Same step numbering offline and online, or an explanation. | H4 |
| 6 | Short help screen. | H10 |
| 7 | Screen-reader notes for each screen. | A8 |
| 8 | Voice or vibration guidance when taking a photo. | A13 |
| 9 | Test the wording of "identificador". | H2 |

Corrections 1 and 2 are done. Corrections 3 to 9 stay as future work: they do not block the Milestone 2 prototype, and several need testing with users first (the Wizard of Oz sessions).

---

## 4. Peer heuristic evaluation (Group 2, Workshop 5) and what we did with it

Another group reviewed the interfaces of the repository (the Milestone 1 screens) with Nielsen's heuristics and sent a report with 12 problems, a top 5 and three usability metrics. We read it critically and took the useful parts.

### 4.1. Findings and decisions

| ID | Problem found | Their criticality | Decision | What changed in Figma |
|---|---|---|---|---|
| P01 | No password recovery or support contact on log-in | 5/8 | **Applied** | 00: link "¿Olvidaste tu contraseña?" and a help line. |
| P02 | Empty form but the group list already has members | 5/8 | **Applied** | 02: heading "Datos del nuevo integrante" and button "+ Agregar al grupo". |
| P03 | No Edit or Remove for members | 6/8 | **Applied** | 02: "Editar" and "Quitar" on each member. |
| P04 | The consent mentions a notice that cannot be read | 7/8 | **Applied** | 03: link "Leer el aviso completo" and new screen 03A. |
| P05 | Recent searches cannot be cleared | 5/8 | **Applied** | 04: "Borrar historial de búsquedas". |
| P06 | The shelter appears before consent | 7/8 | **Applied, adapted** | 05, 05C, 05A and 06: "Protegido hasta verificar". We agree because our own rule says the location is shared only after consent. We do not agree that it is the worst problem (severity 4): the person searching is an authorized volunteer. |
| P07 | The verification answer is hidden and cannot be compared | 8/8 | **Applied** | 06: field "Respuesta de quien busca" and button "Comparar respuesta"; the registered answer is never shown and the system compares it. |
| P08 | The "To verify" tab shows cases from another stage | 6/8 | **Applied** | 06: removed the "In contact" section. |
| P09 | Reunited cases only have a code | 5/8 | **Applied** | 06C: family alias and date. |
| P10 | Map markers have no names | 5/8 | **Applied** | 07: labels on the markers. |
| P11 | No visible way to choose or change who is transferred | 6/8 | **Applied** | 07A, 07B: link "Cambiar persona o grupo". Selection screen 07D added: whole group or another registered group; a minor never moves alone. |
| P12 | "Person to transfer" but the whole group moves | 6/8 | **Applied** | 07A, 07B: "Grupo a trasladar", a note "Se traslada todo el grupo (2 personas)" and the button "Confirmar traslado de 2 personas". |

### 4.2. Critique of the report

**Strong points**

- The problems are concrete, tied to a screen and a heuristic, with severity, frequency and a top 5 with solutions.
- Most findings were real (all 12 changed the design, one of them adapted) and they found problems we had not seen, especially P07, P06 and P04.
- The metrics are linked to the product risk: a registration only counts as successful if it is also safe.

**Weak points**

- P11 has an empty "effect on the user".
- Some severities look high for a prototype: P07 gets 4/4 for severity and 4/4 for frequency from one screen; P06 gets 4/4 although the person who searches is an authorized volunteer.
- The "criticality" adds severity and frequency; this hides the cases with high severity and low frequency.
- P01 is labeled "Help and documentation", but it is closer to error recovery and user control.
- The report evaluates the Milestone 1 screens only. It cannot say anything about the AI feature, photo errors or privacy of photos.
- The effectiveness example assumes that the minor can be left "searchable" by default. In our design, minors are never searchable and there is no switch, so the criterion has to change: success is that the holder's visibility is chosen on purpose and the minor never appears.
- The satisfaction criterion says an average below 2 is bad. On a 5-point scale a score of 3 is already a neutral result; a target of at least 4 is better.
- There is no evidence from real users, and the review was done by three evaluators of one group.

### 4.3. Metrics adopted for our tests

We kept their three dimensions and added them to the Wizard of Oz kit ([wizard-of-oz.md](wizard-of-oz.md)):

| Dimension | Metric | How we use it |
|---|---|---|
| Effectiveness | Task success rate: the task is a success only if the result is safe. | Task T6: register a family with a minor; success means the minor never appears in search results. |
| Efficiency | Time-based efficiency: each attempt gives 1/time if it is done safely and 0 otherwise. | Same T6 and the photo vs. form comparison (T1 vs. T2). |
| Satisfaction | 5-point Likert questionnaire after the task. | Task T7 (transfer) and the final questions; target of at least 4. |
