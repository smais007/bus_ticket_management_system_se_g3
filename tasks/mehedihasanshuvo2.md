# Section 5 – Project Work and Task Implementation

- **Member:** Mehedi Hasan Shuvo
- **GitHub:** `mehedihasanshuvo2`
- **Project:** Bus Ticket Management System (BTMS)

> Update each task status and checklist according to the actual implementation. A Trello status alone is not proof that a feature was implemented or tested.

## Assigned Tasks

### 5.1 Integrate online payment gateway

Support online payment through bKash, Nagad or card using a payment gateway. SRS: FR 4.1.1; US-04.

- **Trello status:** Done

#### Checklist

- [x] Implement the required payment/refund flow
- [x] Validate success, failure and pending states
- [x] Verify transaction records and status updates

#### Implementation / Evidence

- Implementation details: [Add a short description]
- Related files/screens: [Add file names or paths]
- Test result: [Not run / Pass / Fail]
- Evidence: [Add screenshot, commit, or test reference]

### 5.2 Verify payment gateway callback/status

Verify payment status with the gateway before confirming a booking. SRS: FR 4.1.2; US-04.

- **Trello status:** Done

#### Checklist

- [x] Prepare test data and test environment
- [x] Execute the relevant test scenarios
- [x] Record results and report/fix defects

#### Implementation / Evidence

- Implementation details: [Add a short description]
- Related files/screens: [Add file names or paths]
- Test result: [Not run / Pass / Fail]
- Evidence: [Add screenshot, commit, or test reference]

### 5.3 Handle failed and timed-out payments

Release held seats when payment fails or times out, and retain transaction status. SRS: FR 4.1.2; US-03, US-04.

- **Trello status:** Done

#### Checklist

- [x] Implement the required payment/refund flow
- [x] Validate success, failure and pending states
- [x] Verify transaction records and status updates

#### Implementation / Evidence

- Implementation details: [Add a short description]
- Related files/screens: [Add file names or paths]
- Test result: [Not run / Pass / Fail]
- Evidence: [Add screenshot, commit, or test reference]

### 5.4 Create transaction management screen

List online and counter payment transactions. SRS: FR 4.2.1; US-15.

- **Trello status:** Done

#### Checklist

- [x] Create the required screen/layout
- [x] Add the required fields, controls and labels
- [x] Check validation, navigation and empty states

#### Implementation / Evidence

- Implementation details: [Add a short description]
- Related files/screens: [Add file names or paths]
- Test result: [Not run / Pass / Fail]
- Evidence: [Add screenshot, commit, or test reference]

### 5.5 Add transaction filters and totals

Filter transactions by date, payment method, counter and status; show totals. SRS: FR 4.2.2; US-15.

- **Trello status:** Done

#### Checklist

- [x] Implement the required payment/refund flow
- [x] Validate success, failure and pending states
- [x] Verify transaction records and status updates

#### Implementation / Evidence

- Implementation details: [Add a short description]
- Related files/screens: [Add file names or paths]
- Test result: [Not run / Pass / Fail]
- Evidence: [Add screenshot, commit, or test reference]

### 5.6 Build pending refund request view

Display refund requests awaiting Accounts review. SRS: FR 4.3.1; US-16.

- **Trello status:** Done

#### Checklist

- [x] Create the required screen/layout
- [x] Add the required fields, controls and labels
- [x] Check validation, navigation and empty states

#### Implementation / Evidence

- Implementation details: [Add a short description]
- Related files/screens: [Add file names or paths]
- Test result: [Not run / Pass / Fail]
- Evidence: [Add screenshot, commit, or test reference]

### 5.7 Implement cancellation-based refund calculation

Calculate refund amounts according to the configured cancellation policy. SRS: FR 4.3.2; US-05, US-16.

- **Trello status:** Done

#### Checklist

- [x] Implement the required payment/refund flow
- [x] Validate success, failure and pending states
- [x] Verify transaction records and status updates

#### Implementation / Evidence

- Implementation details: [Add a short description]
- Related files/screens: [Add file names or paths]
- Test result: [Not run / Pass / Fail]
- Evidence: [Add screenshot, commit, or test reference]

### 5.8 Implement refund approval/rejection

Allow Accounts staff to approve or reject refund requests and update their status. SRS: FR 4.3.3; US-16.

- **Trello status:** Done

#### Checklist

- [x] Implement the required payment/refund flow
- [x] Validate success, failure and pending states
- [x] Verify transaction records and status updates

#### Implementation / Evidence

- Implementation details: [Add a short description]
- Related files/screens: [Add file names or paths]
- Test result: [Not run / Pass / Fail]
- Evidence: [Add screenshot, commit, or test reference]

### 5.9 Build daily counter cash reconciliation

Compare recorded counter sales with cash declared by each staff member and flag mismatches. SRS: FR 4.4.1–4.4.2; US-17.

- **Trello status:** Done

#### Checklist

- [x] Implement required data retrieval and calculations
- [x] Display the required columns, totals and status
- [x] Verify output and export/print formatting

#### Implementation / Evidence

- Implementation details: [Add a short description]
- Related files/screens: [Add file names or paths]
- Test result: [Not run / Pass / Fail]
- Evidence: [Add screenshot, commit, or test reference]

### 5.10 Generate monthly financial reports

Generate revenue, refund and net income reports and support PDF/Excel export. SRS: FR 4.5.1–4.5.2; US-18.

- **Trello status:** Done

#### Checklist

- [x] Implement required data retrieval and calculations
- [x] Display the required columns, totals and status
- [x] Verify output and export/print formatting

#### Implementation / Evidence

- Implementation details: [Add a short description]
- Related files/screens: [Add file names or paths]
- Test result: [Not run / Pass / Fail]
- Evidence: [Add screenshot, commit, or test reference]

### 5.11 Test concurrent seat booking protection

Verify that simultaneous booking attempts cannot sell the same seat twice. SRS: NFR 4.2.

- **Trello status:** In Progress

#### Checklist

- [x] Prepare test data and test environment
- [ ] Execute the relevant test scenarios
- [ ] Record results and report/fix defects

#### Implementation / Evidence

- Implementation details: [Add a short description]
- Related files/screens: [Add file names or paths]
- Test result: [Not run / Pass / Fail]
- Evidence: [Add screenshot, commit, or test reference]

### 5.12 Run end-to-end customer booking test

Test trip search → seat selection → payment → booking confirmation → e-ticket. SRS: US-02–US-04.

- **Trello status:** In Progress

#### Checklist

- [x] Prepare test data and test environment
- [ ] Execute the relevant test scenarios
- [ ] Record results and report/fix defects

#### Implementation / Evidence

- Implementation details: [Add a short description]
- Related files/screens: [Add file names or paths]
- Test result: [Not run / Pass / Fail]
- Evidence: [Add screenshot, commit, or test reference]

## Member Completion Summary

- Completed tasks (verified): [Number]
- Tasks in progress: [Number]
- Tasks pending: [Number]
- Issues or dependencies: [Write here, or write None]

## Review

- Reviewed by: [Name]
- Review date: [YYYY-MM-DD]
- Review result: [Approved / Changes requested / Pending]
