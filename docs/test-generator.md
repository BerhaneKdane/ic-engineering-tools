# Test generator

Turns a cause & effect matrix into a FAT or SAT test procedure: one test per cause, every step with an action,
the value to inject and the expected result, and blank columns for the actual result, pass / fail, initials
and date. The matrix is checked first, because a procedure built from a faulty matrix repeats the fault.

![The window: test procedure tab](../images/window-test-procedure-tab.png)

![Steps with effect addresses and feedbacks](../images/fat-steps-effects.png)

## Matrix checks (M1-M12)

Every cause has an effect and every effect a cause; every mark is known; no tag appears twice; analog causes
have a setpoint and a direction; voting groups are complete; delays are valid; with the I/O list, every tag
exists, every setpoint lies inside its range, signal types suit causes and effects, feedbacks are present, and every test value falls inside the
instrument's live signal range.
A **Critical** finding makes the procedure a draft, and the tests it touches are blocked.

## How the steps are built

| Rules | What they add |
| --- | --- |
| G1-G8 | Start from the normal state; approach the setpoint without reaching it; bring it beyond; check every linked effect and that the others are unchanged; voting (MooN) rounds; delay windows; latching and reset; bypass; the value in engineering units and in mA with the terminal address |
| F1-F3, effects | Each output's address and the state to check: `DO = 0` on a trip (de-energise-to-trip), `DO = 1` for a run command or an energise-to-trip tag, `AO = 4 / 20 mA`; feedbacks found from the tag letters (XV-201 -> ZSC-201 / ZSO-201) with their expected state; the verb follows the letters (an XY relay "is de-energised") |
| C1-C4, causes | The acceptance criterion where the steps prove it (or a ramp step that records the trip value); a value for "return to normal"; which reset to press; every voting pair for SIL causes |
| B1-B3, behaviour | Sensor faults on every 4-20 mA instrument (wire break 0 mA, over range 22 mA, NE 43 limits) with the voting reaction; bypass refused without authorisation, bypass alarm, time limit; on every trip, the operator screen checks: trip alarm and priority, first-out, event list |
| V1-V4, values and signals | Return values kept clear of every alarm limit; test values inside the live mA range (3.8 to 20.5 mA); a wrong signal type blocks the test; a note on each fault case; preparation checks (forcing, simulation, alarm list) |
| W1-W8, faults and alarms | The fault alarm clears when the fault is removed; fault reaction timing; digital input faults (line monitoring on an emergency stop); acknowledge before reset; a clear alarm list at the start; a trip that must not act while bypassed; the pre-alarm of every SIL instrument; an estimated duration per test |
| D1-D4, document | Reference documents with revisions on the cover, a preparation sheet (test equipment, calibration, firmware and safety program signature), witness and date per test, a punch list |

Information that usually lives in the FDS (fault reaction, reset source, SIL, hysteresis) comes from a project
default that an optional matrix column can override per cause.

These rules come from two rounds of review of a generated procedure, done the way a client's FAT witness would:
27 gaps were logged and every one was closed. The procedure has seven sheets: cover, preparation, test list
(with estimated minutes per test), steps, punch list, matrix check and the settings used.

Example: [`examples/output/FAT_procedure.xlsx`](../examples/output/FAT_procedure.xlsx), from
[`examples/input/CE_Matrix.xlsx`](../examples/input/CE_Matrix.xlsx). The invented matrix has deliberate errors,
so the procedure is marked as a draft.

A generated procedure is reviewed and approved before use. It does not replace the validation of safety
functions under IEC 61511.
