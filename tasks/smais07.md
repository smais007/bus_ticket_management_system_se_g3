# Trello Task Assignments — S M Ariful Islam Shawon (@smais007)

**Role:** Repository Owner & Developer (Route, Bus, Schedule, Operations Reports & Admin Settings)
**Assigned Scopes:** Scope 2, Scope 6, Scope 1 (System Settings & Audit Log), Reliability NFR & Final QA

## Assigned Cards (12 Cards)

1. **Build route management screen** — `Review & Testing`
   - _Details:_ Allow Manager to add/edit routes, origin, destination and boarding points. (SRS: FR 2.1.1; US-10)
   - _Checklist:_ [x] Create screen/layout | [x] Add fields, controls & labels | [ ] Check validation, navigation & empty states

2. **Implement route fare configuration** — `Review & Testing`
   - _Details:_ Set fares by route and bus type and validate against the configured fare limit. (SRS: FR 2.1.2; US-10)
   - _Checklist:_ [x] Implement route/bus/schedule operation | [x] Validate required fields & business rules | [ ] Verify saved data & conflict handling

3. **Build bus registration form** — `Review & Testing`
   - _Details:_ Register buses with registration number, AC/Non-AC type and seat layout. (SRS: FR 2.2.1; US-11)
   - _Checklist:_ [x] Create screen/layout | [x] Add fields, controls & labels | [ ] Check validation, navigation & empty states

4. **Implement bus maintenance status** — `Review & Testing`
   - _Details:_ Allow buses to be marked active or under maintenance and prevent unavailable buses from scheduling. (SRS: FR 2.2.2; US-11)
   - _Checklist:_ [x] Implement route/bus/schedule operation | [x] Validate required fields & business rules | [ ] Verify saved data & conflict handling

5. **Build trip scheduling form** — `Review & Testing`
   - _Details:_ Create trips with route, date, departure time and arrival time. (SRS: FR 2.3.1; US-12)
   - _Checklist:_ [x] Create screen/layout | [x] Add fields, controls & labels | [ ] Check validation, navigation & empty states

6. **Implement bus/driver/supervisor assignment** — `Review & Testing`
   - _Details:_ Assign bus, driver and supervisor to a trip. (SRS: FR 2.3.2; US-12)
   - _Checklist:_ [x] Implement route/bus/schedule operation | [x] Validate required fields & business rules | [ ] Verify saved data & conflict handling

7. **Prevent overlapping trip assignments** — `Review & Testing`
   - _Details:_ Block assigning a bus or staff member to overlapping trips. (SRS: FR 2.3.3; US-12)
   - _Checklist:_ [x] Implement route/bus/schedule operation | [x] Validate required fields & business rules | [ ] Verify saved data & conflict handling

8. **Implement trip cancellation and rescheduling** — `Review & Testing`
   - _Details:_ Allow Manager to cancel a trip or change its departure time. (SRS: FR 2.4.1; US-13)
   - _Checklist:_ [x] Implement route/bus/schedule operation | [x] Validate required fields & business rules | [ ] Verify saved data & conflict handling

9. **Build operations dashboard and occupancy reports** — `Review & Testing`
   - _Details:_ Show today's trips, seats sold, occupancy and route revenue for a selected date range. (SRS: FR 6.1.1–6.1.2; US-14)
   - _Checklist:_ [x] Create screen/layout | [x] Add fields, controls & labels | [ ] Check validation, navigation & empty states

10. **Implement admin settings and audit log** — `Review & Testing`
    - _Details:_ Configure seat-hold time, cancellation policy and fare limits; record and filter administrative actions. (SRS: FR 1.4.1–1.4.3; US-21, US-22)
    - _Checklist:_ [x] Complete implementation/design task | [x] Check task against SRS acceptance criteria | [ ] Review result & record issues

11. **Implement database backup and recovery plan** — `In Progress`
    - _Details:_ Set up daily database backup and document restoration procedure. (SRS: NFR 4.3)
    - _Checklist:_ [x] Configure/implement non-functional control | [ ] Verify behaviour against SRS | [ ] Document test evidence

12. **Prepare final SRS traceability and test evidence** — `Planning`
    - _Details:_ Check that functional requirements map to screens, implemented features and test cases; collect evidence for report. (SRS: Sections 3.2–3.3)
    - _Checklist:_ [ ] Prepare test data & environment | [ ] Execute test scenarios | [ ] Record results & report/fix defects
