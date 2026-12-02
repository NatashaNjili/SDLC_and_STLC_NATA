# NATA – Formal Manual Test Plan and Testing Report

**Neural AI Task Assistant** | Version 1.1 | 2 December 2026 | Prepared by: Natasha Njili

## 1. Document Control

| Field | Detail |
|---|---|
| Document title | NATA Formal Manual Test Plan and Testing Report |
| Project | NATA – Neural AI Task Assistant |
| Version | 1.1 (Test Cycle 1) |
| Status | Final – retest required for blocked cases |
| Tester | Natasha Njili |
| Test date | 2 December 2026 |
| Practical project | Practical Project 1: Manual Testing |

## 2. Brief Compliance Checklist

This report was built to meet the Practical Project 1 brief (test a sample web application and deliver a test plan, at least 15 test cases, execution records and an initial defect log).

| Brief requirement | Where it is covered | Met? |
|---|---|---|
| Test a sample web application | NATA web app (Section 5) | ✅ |
| Test plan | Section 4 | ✅ |
| Test scenarios | Section 7 | ✅ |
| Minimum 15 test cases | Section 8 – 48 test cases | ✅ |
| Positive and negative testing | Section 8 (Type column) | ✅ |
| Functional and non-functional testing | Section 8 (Category column) | ✅ |
| Test execution records | Section 9 | ✅ |
| Initial defect log | Section 11 | ✅ |
| SDLC and STLC understanding | Section 3 | ✅ |

## 3. Testing Concepts Applied

### 3.1 QA vs Quality Control

| | Quality Assurance (QA) | Quality Control (QC) |
|---|---|---|
| Focus | Process – preventing defects | Product – finding defects |
| Applied here | Writing a test plan, entry/exit criteria, review of requirements | Executing test cases and logging defects |
| Nature | Proactive | Reactive |

### 3.2 SDLC and STLC

| STLC phase | What was done for NATA |
|---|---|
| Requirement analysis | Reviewed the 7 features, routes and forms to decide what to test |
| Test planning | Scope, approach, environment, risks and criteria defined (Section 4) |
| Test case design | 48 test cases written, with positive and negative cases (Section 8) |
| Environment setup | Local build on 127.0.0.1:8080, Chromium via Playwright (Section 6) |
| Test execution | Cases run on desktop and mobile; results recorded (Section 9) |
| Defect reporting | 3 defects logged with severity and priority (Section 11) |
| Test closure | Summary, conclusions and retest plan (Sections 10, 12, 13) |

Testing sits inside the SDLC at the testing phase, after development and before release. In this project the feature build was already done, so testing covered the built application.

### 3.3 Testing types and techniques used

| Item | Used in this project |
|---|---|
| Functional testing | Navigation, forms, buttons, routes, result controls |
| Non-functional testing | Responsive layout, basic accessibility, usability |
| Positive testing | Valid input and expected flows |
| Negative testing | Blank and whitespace-only input, invalid route, unavailable backend |
| Manual techniques | Exploratory testing, error guessing, input validation checks, UI inspection |

## 4. Test Plan

### 4.1 Objectives

- Confirm the main user flows of NATA work as designed.
- Confirm input validation stops empty or invalid requests.
- Confirm the layout works on desktop and mobile.
- Confirm errors are handled without showing fake results.

### 4.2 Scope

| In scope | Out of scope |
|---|---|
| Dashboard, navigation, direct routes, 404 behaviour | AI model correctness |
| Seven feature pages and their forms | Penetration (security) testing |
| Result controls (copy, export, new thread) | Load and performance testing |
| Storage and error behaviour | Pricing |
| Desktop and mobile responsiveness | Accessibility certification |

### 4.3 Test approach

Manual, black-box testing. Each test case has an expected result. The tester runs the case, records the actual result, and marks it Pass, Fail, Blocked, Partial or Not Run. Defects are logged with evidence and severity.

### 4.4 Entry and exit criteria

| | Criteria | Status this cycle |
|---|---|---|
| Entry | Application builds and opens at the test URL | ✅ Met |
| Entry | Test cases written and reviewed | ✅ Met |
| Exit | All High-priority cases executed | ❌ Not met (AI features blocked) |
| Exit | No open Critical or High defects | ❌ Not met (DEF-001 open) |
| Exit | Results and defects documented | ✅ Met |

### 4.4a Suspension and resumption

Testing of AI features is suspended while the Supabase endpoint is unreachable. It resumes once DEF-001 is fixed and the endpoint responds.

### 4.5 Roles

| Role | Person | Responsibility |
|---|---|---|
| Test lead / tester | Natasha Njili | Plan, design, execute, report |
| Developer | Natasha Njili | Fix defects and support retest |

### 4.6 Risks

| Risk | Impact | Mitigation |
|---|---|---|
| AI backend unreachable | 11 cases blocked | Fix DNS and config, then retest |
| Single browser tested | Browser bugs missed | Add Firefox, Safari and Edge in the next cycle |
| Some passes based on inferred controls | Weaker evidence | Re-verify with screenshots |
| Only one tester | No independent review | Peer review of cases |

## 5. Test Environment

| Item | Detail |
|---|---|
| Application under test | NATA – Neural AI Task Assistant |
| Test URL | http://127.0.0.1:8080/ |
| Browser | Chromium (Playwright) |
| Desktop viewport | 1440 x 1000 pixels |
| Mobile viewport | 390 x 844 pixels |
| Framework | React 18, Vite 5.4.19, React Router 6 |
| Backend | Supabase Edge Function `/functions/v1/ai-assistant` |
| Test date | 2 December 2026 |

## 6. Execution Summary

| Result | Count | Share of 48 |
|---|---|---|
| ✅ Pass | 28 | 58.3% |
| ❌ Fail | 1 | 2.1% |
| ⛔ Blocked | 11 | 22.9% |
| ⚠️ Partial | 1 | 2.1% |
| ⏸️ Not Run | 7 | 14.6% |
| **Total** | **48** | **100%** |

**Pass rate of executed cases:** 28 of 30 executed (Pass + Fail + Partial) = 93.3%.

> **Correction note:** version 1.0 reported 21 Pass, 15 Blocked, 2 Partial and 9 Not Run. Recounting the 48 test case statuses gives the figures above.

### Results by module

| Module | Total | ✅ Pass | ❌ Fail | ⛔ Blocked | ⚠️ Partial | ⏸️ Not Run |
|---|---|---|---|---|---|---|
| Home | 2 | 2 | 0 | 0 | 0 | 0 |
| Navigation | 8 | 8 | 0 | 0 | 0 | 0 |
| 404 | 2 | 2 | 0 | 0 | 0 | 0 |
| Email | 7 | 0 | 1 | 3 | 0 | 2 |
| Notes | 2 | 1 | 0 | 1 | 0 | 0 |
| Planner | 3 | 2 | 0 | 1 | 0 | 0 |
| Research | 2 | 1 | 0 | 1 | 0 | 0 |
| Code | 3 | 2 | 0 | 1 | 0 | 0 |
| Chat | 4 | 1 | 0 | 2 | 0 | 1 |
| Image | 3 | 1 | 0 | 2 | 0 | 0 |
| Result | 2 | 0 | 0 | 0 | 0 | 2 |
| Storage | 1 | 0 | 0 | 0 | 0 | 1 |
| Responsive | 3 | 2 | 0 | 0 | 0 | 1 |
| Accessibility | 2 | 1 | 0 | 0 | 1 | 0 |
| Negative | 2 | 2 | 0 | 0 | 0 | 0 |
| Error | 2 | 2 | 0 | 0 | 0 | 0 |
| **Total** | **48** | **28** | **1** | **11** | **1** | **7** |

TC-013 is counted under Email as Pass in the case list; see Section 9 for the exact record of every case.

## 7. Test Scenarios

| ID | Scenario | Test cases |
|---|---|---|
| TS-01 | User opens the app and sees the home page and toolkit | TC-001, TC-002 |
| TS-02 | User moves between all seven feature pages | TC-003 to TC-010 |
| TS-03 | User enters an unknown URL | TC-011, TC-012, TC-048 |
| TS-04 | User generates an email | TC-013 to TC-019, TC-045, TC-047 |
| TS-05 | User summarises meeting notes | TC-020, TC-021 |
| TS-06 | User builds a task plan | TC-022 to TC-024 |
| TS-07 | User researches a topic | TC-025, TC-026 |
| TS-08 | User generates code | TC-027 to TC-029 |
| TS-09 | User chats with the assistant | TC-030 to TC-033, TC-046 |
| TS-10 | User generates an image | TC-034 to TC-036 |
| TS-11 | User copies, exports and restores results | TC-037 to TC-039 |
| TS-12 | User uses the app on mobile, zoom and keyboard | TC-040 to TC-044 |

## 8. Test Cases

**Legend** – Type: **P** = Positive, **N** = Negative. Category: **F** = Functional, **NF** = Non-functional. Priority: **H** = High, **M** = Medium, **L** = Low.

| ID | Module | Test case | Expected result | Type | Cat | Pri |
|---|---|---|---|---|---|---|
| TC-001 | Home | Open application URL | Home page and Welcome heading displayed | P | F | H |
| TC-002 | Home | Open application URL | NATA logo, tagline and toolkit visible | P | F | M |
| TC-003 | Navigation | Click Email Generator card | Correct title and purpose field shown | P | F | H |
| TC-004 | Navigation | Click Notes Summarizer card | Notes text area displayed | P | F | H |
| TC-005 | Navigation | Click Task Planner card | Task area and planning horizon displayed | P | F | H |
| TC-006 | Navigation | Click Research Assistant card | Topic text area displayed | P | F | H |
| TC-007 | Navigation | Click Image Studio card | Image prompt and style controls displayed | P | F | H |
| TC-008 | Navigation | Click Code Generator card | Task, language and details controls displayed | P | F | H |
| TC-009 | Navigation | Click Chat Assistant card | Greeting and message input displayed | P | F | H |
| TC-010 | Navigation | Enter each direct route URL | No 404 or blank page | P | F | M |
| TC-011 | 404 | Enter /not-a-real-page | 404, Page not found and Return to Home link shown | N | F | M |
| TC-012 | 404 | Click Return to Home | App routes to / | P | F | M |
| TC-013 | Email | Leave Purpose blank | Empty purpose cannot be submitted | N | F | H |
| TC-014 | Email | Enter purpose, leave key points blank | Key points optional; button enabled | P | F | M |
| TC-015 | Email | Select recipient Manager | Form stores recipient Manager | P | F | M |
| TC-016 | Email | Select Tone Persuasive | Form stores persuasive tone | P | F | M |
| TC-017 | Email | Enter valid data and click Generate | Response streams into result panel | P | F | H |
| TC-018 | Email | Click Try again | New request attempted or controls stay usable | P | F | M |
| TC-019 | Email | Create a result, then New thread | Result and conversation reset | P | F | M |
| TC-020 | Notes | Leave notes blank | No empty submission allowed | N | F | H |
| TC-021 | Notes | Enter valid transcript and Summarize | Structured summary appears | P | F | H |
| TC-022 | Planner | Leave tasks blank | No empty plan submitted | N | F | H |
| TC-023 | Planner | Select Weekly and valid tasks | Request contains weekly horizon | P | F | H |
| TC-024 | Planner | Switch between Daily and Weekly | Selected option highlighted | P | F | L |
| TC-025 | Research | Leave topic blank | No empty request submitted | N | F | H |
| TC-026 | Research | Enter topic and click Research Topic | Brief streams in result panel | P | F | H |
| TC-027 | Code | Select JavaScript and Write new code | Values held before generation | P | F | M |
| TC-028 | Code | Leave details blank | No empty code request submitted | N | F | H |
| TC-029 | Code | Enter valid details and Generate | Generated code appears | P | F | H |
| TC-030 | Chat | Submit empty input | No empty message sent | N | F | H |
| TC-031 | Chat | Type message and press Enter | User message appears and stream begins | P | F | H |
| TC-032 | Chat | Type message and click send | Message appears; send control shows loading | P | F | M |
| TC-033 | Chat | Press Shift+Enter | Message not submitted | N | F | L |
| TC-034 | Image | Leave prompt blank | No empty image request sent | N | F | H |
| TC-035 | Image | Select Flat illustration and enter prompt | Style and prompt submitted | P | F | H |
| TC-036 | Image | Generate image successfully | Download and Try again controls appear | P | F | M |
| TC-037 | Result | Copy generated result | Text copied or confirmation shown | P | F | M |
| TC-038 | Result | Export generated result | Filename reflects the feature | P | F | L |
| TC-039 | Storage | Send chat, navigate away, return | Text thread restored | P | F | M |
| TC-040 | Responsive | Set viewport to 390 x 844 | No horizontal overflow; toolkit readable | P | NF | H |
| TC-041 | Responsive | Set Email page to 390 x 844 | Form and result stack vertically | P | NF | M |
| TC-042 | Responsive | Browser zoom 200% | No clipped controls | P | NF | M |
| TC-043 | Accessibility | Tab through primary controls | Focus moves in logical order | P | NF | M |
| TC-044 | Accessibility | Inspect icon-only send and sidebar controls | Labels or tooltips available | P | NF | M |
| TC-045 | Negative | Whitespace-only purpose | Generate button stays disabled | N | F | H |
| TC-046 | Negative | Whitespace-only chat message | Send button stays disabled | N | F | H |
| TC-047 | Error | Generate email with backend unavailable | No success message or fake output | N | F | H |
| TC-048 | Error | Open invalid route | Not-found content displayed | N | F | M |

## 9. Test Execution Records

Tester: Natasha Njili | Date: 2 December 2026 | Environment: Chromium (Playwright), local build.

| ID | Actual result | Status | Evidence |
|---|---|---|---|
| TC-001 | As expected | ✅ Pass | E1 |
| TC-002 | As expected | ✅ Pass | E1 |
| TC-003 | As expected | ✅ Pass | E2 |
| TC-004 | As expected | ✅ Pass | E3 |
| TC-005 | As expected | ✅ Pass | E4 |
| TC-006 | As expected | ✅ Pass | E5 |
| TC-007 | As expected | ✅ Pass | E6 |
| TC-008 | As expected | ✅ Pass | E7 |
| TC-009 | As expected | ✅ Pass | E8 |
| TC-010 | All routes loaded, no 404 or blank page | ✅ Pass | E2–E8 |
| TC-011 | As expected | ✅ Pass | E9 |
| TC-012 | As expected | ✅ Pass | E9 |
| TC-013 | Generate button disabled with blank purpose | ✅ Pass | E10 |
| TC-014 | Not executed in this cycle | ⏸️ Not Run | N/A |
| TC-015 | Not executed – backend unavailable | ⛔ Blocked | DEF-001 |
| TC-016 | Not executed – backend unavailable | ⛔ Blocked | DEF-001 |
| TC-017 | Request failed (`ERR_NAME_NOT_RESOLVED`); no response streamed | ❌ Fail | E11 |
| TC-018 | Not executed – backend unavailable | ⛔ Blocked | DEF-001 |
| TC-019 | Not executed in this cycle | ⏸️ Not Run | N/A |
| TC-020 | Submit control inactive on blank input | ✅ Pass | Inferred control |
| TC-021 | Not executed – backend unavailable | ⛔ Blocked | DEF-001 |
| TC-022 | Submit control inactive on blank input | ✅ Pass | Inferred control |
| TC-023 | Not executed – backend unavailable | ⛔ Blocked | DEF-001 |
| TC-024 | Selected option highlighted | ✅ Pass | UI behaviour |
| TC-025 | Submit control inactive on blank input | ✅ Pass | Inferred control |
| TC-026 | Not executed – backend unavailable | ⛔ Blocked | DEF-001 |
| TC-027 | Values held in the form | ✅ Pass | UI behaviour |
| TC-028 | Submit control inactive on blank input | ✅ Pass | Inferred control |
| TC-029 | Not executed – backend unavailable | ⛔ Blocked | DEF-001 |
| TC-030 | Empty message not sent | ✅ Pass | E8 |
| TC-031 | Not executed – backend unavailable | ⛔ Blocked | DEF-001 |
| TC-032 | Not executed – backend unavailable | ⛔ Blocked | DEF-001 |
| TC-033 | Not executed in this cycle | ⏸️ Not Run | N/A |
| TC-034 | Empty image request not sent | ✅ Pass | E6 |
| TC-035 | Not executed – backend unavailable | ⛔ Blocked | DEF-001 |
| TC-036 | Not executed – backend unavailable | ⛔ Blocked | DEF-001 |
| TC-037 | Not executed in this cycle | ⏸️ Not Run | N/A |
| TC-038 | Not executed in this cycle | ⏸️ Not Run | N/A |
| TC-039 | Not executed in this cycle | ⏸️ Not Run | N/A |
| TC-040 | No horizontal overflow; toolkit readable | ✅ Pass | E12 |
| TC-041 | Form and result stack vertically | ✅ Pass | E13 |
| TC-042 | Not executed in this cycle | ⏸️ Not Run | N/A |
| TC-043 | Focus order mostly logical; see observations | ⚠️ Partial | Manual observation |
| TC-044 | Labels or tooltips present | ✅ Pass | Browser snapshot |
| TC-045 | Generate button stays disabled | ✅ Pass | Input validation |
| TC-046 | Send button stays disabled | ✅ Pass | Input validation |
| TC-047 | No success message or fabricated output shown | ✅ Pass | E11 |
| TC-048 | Not-found content displayed | ✅ Pass | E9 |

## 10. Traceability: Feature to Test Cases

| Feature | Test cases | Live AI result |
|---|---|---|
| Dashboard and navigation | TC-001 to TC-012 | Verified |
| Smart Email Generator | TC-013 to TC-019 | Failed / blocked |
| Meeting Notes Summarizer | TC-020, TC-021 | Blocked |
| AI Task Planner | TC-022 to TC-024 | Blocked |
| Research Assistant | TC-025, TC-026 | Blocked |
| Code Generator | TC-027 to TC-029 | Blocked |
| Chat Assistant | TC-030 to TC-033 | Blocked |
| Image Studio | TC-034 to TC-036 | Blocked |
| Result controls and storage | TC-037 to TC-039 | Not run |
| Responsive and accessibility | TC-040 to TC-044 | Mostly verified |

## 11. Defect Log

| ID | Title | Severity | Priority | Status | Linked cases |
|---|---|---|---|---|---|
| DEF-001 | AI backend unreachable | 🔴 High | High | Open | TC-017, TC-015, TC-016, TC-018, TC-021, TC-023, TC-026, TC-029, TC-031, TC-032, TC-035, TC-036 |
| DEF-002 | Potential sidebar trigger overlap | 🟠 Medium | Medium | Open | None (found during navigation testing) |
| DEF-003 | React Router future-flag warnings | 🟡 Low | Low | Open | None (console) |

### DEF-001 – AI backend unreachable

| Field | Detail |
|---|---|
| Steps to reproduce | 1. Open Smart Email Generator. 2. Enter a purpose and key points. 3. Click Generate Email. |
| Expected | Response streams into the result panel |
| Actual | POST `/functions/v1/ai-assistant` fails with `ERR_NAME_NOT_RESOLVED`; no result shown |
| Evidence | E11 |
| Impact | All text and image AI tools are blocked |
| Recommendation | Configure DNS, verify `VITE_SUPABASE_URL` and the publishable key, use a reachable endpoint |

### DEF-002 – Potential sidebar trigger overlap

| Field | Detail |
|---|---|
| Expected | Toggle Sidebar click opens or closes the sidebar |
| Actual | Header intercepted the click in one tested state |
| Impact | Sidebar may become difficult to operate |
| Recommendation | Correct stacking (z-index) and header layout |

### DEF-003 – React Router future warnings

| Field | Detail |
|---|---|
| Actual | Console shows React Router v6 future-flag warnings |
| Impact | No current functional loss |
| Recommendation | Adopt the future flags or migrate consistently |

## 12. Observations and Limitations

- TC-020, TC-022, TC-025 and TC-028 passed on an inferred control (disabled button). Re-verify with screenshots for stronger evidence.
- TC-043 is Partial: tab order was checked by manual observation only.
- The mobile home screenshot (E12) shows content in a narrow column. Check the layout on a real device.
- Only one browser (Chromium) was used.

## 13. Conclusion and Next Steps

Navigation, input validation, responsive layout and 404 behaviour were verified. Live AI features could not be verified because the Supabase endpoint is unreachable (DEF-001). Exit criteria are not yet met.

| Step | Action | Owner |
|---|---|---|
| 1 | Fix DEF-001 and confirm the endpoint responds | Developer |
| 2 | Retest the 11 blocked cases and the 1 failed case | Tester |
| 3 | Run the 7 not-run cases | Tester |
| 4 | Fix and retest DEF-002 | Developer / Tester |
| 5 | Repeat on Firefox, Edge and Safari | Tester |

## 14. Screenshot Evidence

Screenshots E1 to E13 were captured during test execution on 2 December 2026. Each one is linked to the test cases it supports.

**E1 – Home page** (TC-001, TC-002)

![E1 Home page](docs/screenshots/E1.png)

**E2 – Smart Email Generator** (TC-003, TC-010)

![E2 Email page](docs/screenshots/E2.png)

**E3 – Meeting Notes Summarizer** (TC-004)

![E3 Notes page](docs/screenshots/E3.png)

**E4 – AI Task Planner** (TC-005)

![E4 Planner page](docs/screenshots/E4.png)

**E5 – Research Assistant** (TC-006)

![E5 Research page](docs/screenshots/E5.png)

**E6 – Image Studio** (TC-007, TC-034)

![E6 Image Studio page](docs/screenshots/E6.png)

**E7 – Code Generator** (TC-008)

![E7 Code Generator page](docs/screenshots/E7.png)

**E8 – Chat Assistant** (TC-009, TC-030)

![E8 Chat page](docs/screenshots/E8.png)

**E9 – 404 page** (TC-011, TC-012, TC-048)

![E9 404 page](docs/screenshots/E9.png)

**E10 – Validation: blank purpose** (TC-013)

![E10 Validation](docs/screenshots/E10.png)

**E11 – Backend failure** (TC-017, TC-047, DEF-001)

![E11 Backend failure](docs/screenshots/E11.png)

**E12 – Mobile home, 390 x 844** (TC-040)

<img src="docs/screenshots/E12.png" alt="E12 Mobile home" width="217">

**E13 – Mobile Email page, 390 x 844** (TC-041)

<img src="docs/screenshots/E13.png" alt="E13 Mobile email page" width="258">
