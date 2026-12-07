# Learning Practice: Black-Box Testing, Part 2

**Application under test:** North Vacation Booking (reservation requirements)
**Techniques:** Decision table testing and state transition testing (black-box; no application code was viewed)

**Pricing formula used for expected prices:**

```
total = (nights × $200) + (max(0, guests − 5) × $25 × nights) + $50 cleaning fee
```

---

## Step 1: Conditions and Actions

### Conditions

| ID | Condition                                                         | Requirement                                        |
| -- | ----------------------------------------------------------------- | -------------------------------------------------- |
| C1 | The check-in and checkout dates are valid (check-in before checkout) | The check-in date must be before the checkout date. |
| C2 | The reservation is between 1 and 31 nights                        | A reservation must be between 1 and 31 nights.     |
| C3 | The reservation includes between 1 and 12 guests                  | A reservation must include between 1 and 12 guests. |
| C4 | Every requested night is available                                | Every night in the requested date range must be available. |
| C5 | The reservation includes more than five guests                    | Each guest over five costs an additional $25 per night. |

### Actions

| ID | Action                          | Requirement                                                     |
| -- | ------------------------------- | --------------------------------------------------------------- |
| A1 | Create the reservation          | A new valid reservation begins in the `Pending` state.          |
| A2 | Calculate the standard price    | $200 per night plus a one-time $50 cleaning fee.                |
| A3 | Add the extra guest fee         | $25 per guest over five, per night.                             |
| A4 | Raise a `ValueError`            | Invalid reservation information raises a `ValueError`.          |
| A5 | Raise an `UnavailableError`     | An unavailable reservation raises an `UnavailableError`.        |

---

## Step 2: Decision Table

| Conditions and Actions         | Rule 1 | Rule 2 | Rule 3 | Rule 4 | Rule 5 | Rule 6 |
| ------------------------------ | :----: | :----: | :----: | :----: | :----: | :----: |
| Dates are valid                |   T    |   T    |   F    |   T    |   T    |   T    |
| Number of nights is valid      |   T    |   T    |   -    |   F    |   T    |   T    |
| Number of guests is valid      |   T    |   T    |   -    |   -    |   F    |   T    |
| Requested nights are available |   T    |   T    |   -    |   -    |   -    |   F    |
| More than five guests          |   F    |   T    |   -    |   -    |   -    |   -    |
| **Create reservation**         |   X    |   X    |        |        |        |        |
| **Calculate standard price**   |   X    |   X    |        |        |        |        |
| **Add extra guest fee**        |        |   X    |        |        |        |        |
| **Raise `ValueError`**         |        |        |   X    |   X    |   X    |        |
| **Raise `UnavailableError`**   |        |        |        |        |        |   X    |

- **Rule 1:** All information is valid and available with five or fewer guests. The reservation is created at the standard price.
- **Rule 2:** All information is valid and available with more than five guests. The reservation is created at the standard price plus the extra guest fee.
- **Rule 3:** Check-in is on or after checkout. A `ValueError` is raised; no other condition matters.
- **Rule 4:** The dates are in order, but the stay is longer than 31 nights. A `ValueError` is raised.
- **Rule 5:** Dates and nights are valid, but the guest count is outside 1–12. A `ValueError` is raised.
- **Rule 6:** All information is valid, but at least one requested night is already booked. An `UnavailableError` is raised.

> **Assumption:** Invalid reservation information is checked before availability, so an invalid request raises `ValueError` whether or not the dates are available. That is why availability is `-` in Rules 3–5.

---

## Step 3: Decision Table Test Cases

All dates are in 2027.

### DT01: Valid Reservation With No Extra Guest Fee (Rule 1)

- **Conditions:** Dates valid = T, nights valid = T, guests valid = T, available = T, more than five guests = F
- **Check-in:** October 10
- **Checkout:** October 15 (5 nights)
- **Number of guests:** 4
- **Availability:** Every requested night is available.
- **Expected Action:** The reservation is created at the standard price.
- **Expected Price:** `$1,050`
  - Five nights at $200: `$1,000`
  - One-time cleaning fee: `$50`

### DT02: Valid Reservation With Extra Guest Fee (Rule 2)

- **Conditions:** Dates valid = T, nights valid = T, guests valid = T, available = T, more than five guests = T
- **Check-in:** October 10
- **Checkout:** October 15 (5 nights)
- **Number of guests:** 7
- **Availability:** Every requested night is available.
- **Expected Action:** The reservation is created and the extra guest fee is added.
- **Expected Price:** `$1,300`
  - Five nights at $200: `$1,000`
  - Two extra guests × $25 × 5 nights: `$250`
  - One-time cleaning fee: `$50`

### DT03: Check-in After Checkout (Rule 3)

- **Conditions:** Dates valid = F
- **Check-in:** October 15
- **Checkout:** October 10
- **Number of guests:** 4
- **Availability:** Every night from October 10 to 15 is available.
- **Expected Action:** No reservation is created.
- **Expected Exception:** `ValueError`

### DT04: Stay Longer Than 31 Nights (Rule 4)

- **Conditions:** Dates valid = T, nights valid = F
- **Check-in:** October 1
- **Checkout:** November 5 (35 nights)
- **Number of guests:** 4
- **Availability:** Every requested night is available.
- **Expected Action:** No reservation is created.
- **Expected Exception:** `ValueError`

### DT05: Too Few Guests (Rule 5)

- **Conditions:** Dates valid = T, nights valid = T, guests valid = F
- **Check-in:** October 10
- **Checkout:** October 15 (5 nights)
- **Number of guests:** 0
- **Availability:** Every requested night is available.
- **Expected Action:** No reservation is created.
- **Expected Exception:** `ValueError`

### DT06: Too Many Guests (Rule 5)

- **Conditions:** Dates valid = T, nights valid = T, guests valid = F
- **Check-in:** October 10
- **Checkout:** October 15 (5 nights)
- **Number of guests:** 13
- **Availability:** Every requested night is available.
- **Expected Action:** No reservation is created, and no extra guest fee is calculated.
- **Expected Exception:** `ValueError`

### DT07: Requested Night Unavailable (Rule 6)

- **Conditions:** Dates valid = T, nights valid = T, guests valid = T, available = F
- **Check-in:** October 10
- **Checkout:** October 15 (5 nights)
- **Number of guests:** 4
- **Availability:** The night of October 12 is already booked.
- **Expected Action:** No reservation is created.
- **Expected Exception:** `UnavailableError`

### Decision Table Test Summary

| Test ID | Rule | Check-in → Checkout | Guests | Availability     | Expected Result     |
| ------- | :--: | ------------------- | :----: | ---------------- | ------------------- |
| DT01    |  1   | Oct 10 → Oct 15     |   4    | All available    | Created, `$1,050`   |
| DT02    |  2   | Oct 10 → Oct 15     |   7    | All available    | Created, `$1,300`   |
| DT03    |  3   | Oct 15 → Oct 10     |   4    | All available    | `ValueError`        |
| DT04    |  4   | Oct 1 → Nov 5       |   4    | All available    | `ValueError`        |
| DT05    |  5   | Oct 10 → Oct 15     |   0    | All available    | `ValueError`        |
| DT06    |  5   | Oct 10 → Oct 15     |   13   | All available    | `ValueError`        |
| DT07    |  6   | Oct 10 → Oct 15     |   4    | Oct 12 booked    | `UnavailableError`  |

---

## Step 4: Reservation States and Events

### Reservation States

| State        | Description                                                       |
| ------------ | ----------------------------------------------------------------- |
| `Pending`    | A new valid reservation that has not been paid for yet.           |
| `Confirmed`  | Payment succeeded; the reservation is waiting for its check-in date. |
| `Checked In` | The guest has checked in on the check-in date.                    |
| `Completed`  | The guest has checked out. This is a final state.                 |
| `Cancelled`  | Payment failed or the reservation was cancelled. This is a final state. |

### Events

| Event             | Description                                         |
| ----------------- | --------------------------------------------------- |
| Payment succeeds  | The guest's payment is processed successfully.      |
| Payment fails     | The guest's payment is declined.                    |
| Guest cancels     | The guest cancels the reservation.                  |
| Guest checks in   | The guest checks in.                                |
| Guest checks out  | The guest checks out.                               |

---

## Step 5: State Transition Table

| #   | Current State | Event                                   | Expected State | Expected Result                                                     | Type    |
| --- | ------------- | --------------------------------------- | -------------- | ------------------------------------------------------------------- | ------- |
| T1  | Pending       | Payment succeeds                        | Confirmed      | The reservation is confirmed.                                       | Valid   |
| T2  | Pending       | Payment fails                           | Cancelled      | The reservation is cancelled and the dates are released.            | Valid   |
| T3  | Pending       | Guest cancels                           | Cancelled      | The reservation is cancelled and the dates are released.            | Valid   |
| T4  | Confirmed     | Guest checks in (on the check-in date)  | Checked In     | The guest is checked in.                                            | Valid   |
| T5  | Confirmed     | Guest cancels                           | Cancelled      | The reservation is cancelled and the dates are released.            | Valid   |
| T6  | Checked In    | Guest checks out                        | Completed      | The reservation is completed.                                       | Valid   |
| T7  | Pending       | Guest checks in                         | Pending        | An `InvalidStateError` is raised (not paid/confirmed yet).          | Invalid |
| T8  | Confirmed     | Guest checks in (before check-in date)  | Confirmed      | An `InvalidStateError` is raised (check-in only on the check-in date). | Invalid |
| T9  | Confirmed     | Payment succeeds                        | Confirmed      | An `InvalidStateError` is raised (payment only applies to `Pending`). | Invalid |
| T10 | Checked In    | Guest cancels                           | Checked In     | An `InvalidStateError` is raised (only pending or confirmed reservations may be cancelled). | Invalid |
| T11 | Cancelled     | Guest checks in                         | Cancelled      | An `InvalidStateError` is raised (cancelled reservations cannot change). | Invalid |
| T12 | Cancelled     | Payment succeeds                        | Cancelled      | An `InvalidStateError` is raised (cancelled reservations cannot change). | Invalid |
| T13 | Completed     | Guest cancels                           | Completed      | An `InvalidStateError` is raised (completed reservations cannot change). | Invalid |
| T14 | Completed     | Guest checks in                         | Completed      | An `InvalidStateError` is raised (completed reservations cannot change). | Invalid |

**Totals:** 6 valid transitions, 8 invalid transitions, 14 transitions.

---

## Step 6: State Transition Test Cases

### Single-Transition Tests

| Test ID | Starting State | Event                                  | Expected State | Expected Result                                          | Transition Type |
| ------- | -------------- | -------------------------------------- | -------------- | -------------------------------------------------------- | --------------- |
| ST01    | Pending        | Payment succeeds                       | Confirmed      | The reservation is confirmed.                            | Valid           |
| ST02    | Pending        | Payment fails                          | Cancelled      | The reservation is cancelled and the dates are released. | Valid           |
| ST03    | Pending        | Guest cancels                          | Cancelled      | The reservation is cancelled and the dates are released. | Valid           |
| ST04    | Confirmed      | Guest checks in on the check-in date   | Checked In     | The guest is checked in.                                 | Valid           |
| ST05    | Confirmed      | Guest cancels                          | Cancelled      | The reservation is cancelled and the dates are released. | Valid           |
| ST06    | Checked In     | Guest checks out                       | Completed      | The reservation is completed.                            | Valid           |
| ST07    | Pending        | Guest attempts to check in             | Pending        | An `InvalidStateError` is raised.                        | Invalid         |
| ST08    | Confirmed      | Guest attempts to check in a day early | Confirmed      | An `InvalidStateError` is raised.                        | Invalid         |
| ST09    | Confirmed      | Payment succeeds again                 | Confirmed      | An `InvalidStateError` is raised.                        | Invalid         |
| ST10    | Checked In     | Guest attempts to cancel               | Checked In     | An `InvalidStateError` is raised.                        | Invalid         |
| ST11    | Cancelled      | Guest attempts to check in             | Cancelled      | An `InvalidStateError` is raised.                        | Invalid         |
| ST12    | Cancelled      | Payment succeeds                       | Cancelled      | An `InvalidStateError` is raised.                        | Invalid         |
| ST13    | Completed      | Guest attempts to cancel               | Completed      | An `InvalidStateError` is raised.                        | Invalid         |
| ST14    | Completed      | Guest attempts to check in             | Completed      | An `InvalidStateError` is raised.                        | Invalid         |

### Sequence Tests

#### ST15: Complete Reservation Sequence

- **Starting State:** New valid reservation (October 10 → October 15, 4 guests, $1,050)
- **Events:** Reservation created → Payment succeeds → Guest checks in on October 10 → Guest checks out on October 15
- **Expected States:** `Pending` → `Confirmed` → `Checked In` → `Completed`
- **Expected Result:** Each transition succeeds with no exception, and the reservation ends in `Completed`.
- **Transition Type:** Valid sequence

#### ST16: Cancellation Sequence

- **Starting State:** New valid reservation (October 10 → October 15, 4 guests)
- **Events:** Reservation created → Payment succeeds → Guest cancels → Guest attempts to check in
- **Expected States:** `Pending` → `Confirmed` → `Cancelled` → `Cancelled`
- **Expected Result:** The reservation is confirmed, then cancelled and its dates are released. The check-in attempt raises an `InvalidStateError`, and the reservation stays `Cancelled`.
- **Transition Type:** Valid sequence ending with an invalid transition

#### ST17: Failed Payment Sequence

- **Starting State:** New valid reservation (October 10 → October 15, 4 guests)
- **Events:** Reservation created → Payment fails → Payment succeeds
- **Expected States:** `Pending` → `Cancelled` → `Cancelled`
- **Expected Result:** The failed payment cancels the reservation and releases the dates. The later payment raises an `InvalidStateError`, and the reservation stays `Cancelled`.
- **Transition Type:** Valid sequence ending with an invalid transition

**Totals:** 17 state transition test cases (6 valid, 8 invalid, 3 sequences).

---

## Citations

GeeksforGeeks. (n.d.). _Decision table based testing in software testing_. https://www.geeksforgeeks.org/software-engineering/decision-table-based-testing-in-software-testing/

GeeksforGeeks. (n.d.). _State transition testing_. https://www.geeksforgeeks.org/software-engineering/state-transition-testing/

## AI Transparency

AI (Claude) was used to help draft the decision table, state transition table, and test cases. I reviewed the work against the requirements.
