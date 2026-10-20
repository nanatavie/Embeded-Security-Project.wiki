
## 1. Objective

The firmware running on the Arduino Uno protects a "vault" behind a password check. With no access to the source code, the goal was to:

1. physically figure out how to talk to the target,
2. bypass the password verification,
3. document the approach as an attack tree.

## 2. Reconnaissance — finding the right UART pins

The target's connector wasn't documented, so the first step was identifying which Arduino pin carried the UART signal.

- A **logic analyzer** (Saleae/PulseView) was hooked up to pins `D0`–`D7`, watching for activity right after an Arduino reset.
- Only one pin showed transitions at boot time (while the welcome message was being sent): the **Arduino's TX, on pin 11**.

![Logic analyzer capture at reset](images/logic-analyzer-reset.png)

- By deduction (standard UART header layout), RX was assumed to be on **pin 10 or pin 12**, to be confirmed by testing actual communication.
- Final wiring, using the USB-UART adapter:

| USB-UART adapter | Arduino Uno |
| --- | --- |
| Pin 1 (GND) | GND |
| Pin 4 (TX) | Pin 10 (assumed RX) |
| Pin 5 (RX) | Pin 11 (confirmed TX) |

## 3. First contact with the target

With this wiring, PuTTY (COM4) finally showed the target's boot message:

```
Welcome to the vault. This is not the main entrance.
```

![PuTTY COM4 — welcome message](images/putty-welcome.png)

This message is a deliberate hint from the challenge: there is apparently a different "main entrance" (most likely the normal path through the CW-Nano's onboard STM32), and this is just a debug back door. Earlier connection attempts (wrong port / bad serial sync) produced an unstable stream, with duplicated or truncated lines (`No input. Enter password:` / `Enter password:` repeating) until the wiring and serial sync were right.

![PuTTY COM14 — attempt with a misaligned port](images/putty-no-input.png)

Once the target was stable, it answered every attempt with `>> ACCESS DENIED` followed by `Enter password:`, which confirms that a plain brute-force of the password isn't realistic — a side channel was needed.

## 4. From password checking to power analysis (SPA)

### 4.1 Putting the CW-Nano's internal STM32 in high-Z

Before measuring the external target, the `gpio-tristate` firmware was flashed onto the CW-Nano's internal STM32F0 so it wouldn't pollute the current measurements (a standard step documented in the course wiki).

### 4.2 Measurement setup

- Common GND, VREF tied to the Arduino's 5V, CW-Nano RX/TX on pins 10/12.
- The capture **trigger** (CW-Nano GPIO4) was wired to **Arduino pin 13**: it stays high for the entire duration of the password check in the firmware, which lets the acquisition start exactly at the right moment.
- `capture_guess()`: arms the scope, sends the guess, captures the power trace during the comparison, then drains the serial response to stay synchronized (1 attempt = 1 trace, no drift).

### 4.3 Attack principle (SPA — Simple Power Analysis)

The starting hypothesis (given as a hint on the wiki: the first character is `f`) was used to validate the method before automating it:

1. For each candidate character (`!`…`~`), capture an averaged power trace (to reduce noise).
2. At every sample, compute how far each candidate's trace deviates from the mean of all candidates.
3. **The leakage instant** is the sample where this deviation is largest: the moment where the firmware's character-by-character comparison leaks a measurable power difference depending on whether the tested character is correct.
4. At that exact instant, the candidate furthest from the mean is taken as the correct character.

Validation result: `'f'` indeed comes out on top (score 0.34, well ahead of the runner-up at 0.08), confirming the leakage is exploitable.

### 4.4 Full attack, character by character

The method was then looped, one position at a time, prefixing the already-recovered password each time (`score_position(prefix)`), until the target responded with something other than `ACCESS DENIED`.

Two scoring variants were compared on the exact same traces at each position:

- **Method A** (the one that found `'f'`): deviation from the mean, at the instant of maximum spread — this is the one used to build the final password, with a statistical margin of 5 to 8 σ at each position, clearly cleaner than Method B (deviation from the median, integrated over the whole trace, 3 to 4 σ margin).

## 5. Result

After 8 positions, the target finally answered:

```
>> ACCESS GRANTED: running protected section
Here is your salt: 49527679
Here is your hash: 05F730DB852CDFDB08140A0031093F1A65842FFA4D5092FE5495787EA02D3EF4

Enter password:
```

**Recovered password: `f7-@Jp0w`**

As a bonus, gaining access also dumped the salt and hash stored by the protected section, opening the door to a complementary offline attack on the hash if needed.

## 6. Attack tree

```mermaid
graph TD
    GOAL["Obtain the vault password<br/>(access to the protected section)"]

    GOAL --> PHYS["1. Establish a physical channel<br/>to the target (AND)"]
    GOAL --> BYPASS["2. Bypass the password<br/>verification (OR)"]

    PHYS --> PHYS1["Scan pins at reset<br/>with the logic analyzer"]
    PHYS --> PHYS2["Identify TX = pin 11,<br/>deduce RX = pin 10/12"]
    PHYS --> PHYS3["Wire the USB-UART adapter<br/>(TX/RX crossover)"]
    PHYS --> PHYS4["Validate the serial link<br/>(boot message received)"]

    BYPASS --> BF["2a. Plain brute force<br/>on the password"]
    BF --> BF1["❌ Search space too large<br/>(8+ printable chars)"]

    BYPASS --> GLITCH["2b. Voltage glitching<br/>(VCC crowbar, not used here)"]
    GLITCH --> GL1["Available on the CW-Nano<br/>but not exploited in this run"]

    BYPASS --> SPA["2c. Side channel: character-by-character<br/>power analysis (AND)"]

    SPA --> SPA1["Flash tristate firmware<br/>on the CW-Nano's internal STM32"]
    SPA --> SPA2["Wire trigger to pin 13<br/>(high during verification)"]
    SPA --> SPA3["Capture an averaged power trace<br/>per candidate character"]
    SPA --> SPA4["Locate the leakage instant<br/>(max deviation between candidates)"]
    SPA --> SPA5["Pick the most deviant candidate<br/>at that instant"]
    SPA --> SPA6["Repeat position by position,<br/>prefixing the recovered password"]

    SPA6 --> RESULT["✅ Password recovered: f7-@Jp0w<br/>ACCESS GRANTED + salt/hash exfiltrated"]
    RESULT --> GOAL2["3. (Optional) Crack the hash<br/>offline with salt + hash"]
```

*Reading guide: "AND" nodes must all be completed to progress down that branch (e.g. the whole "physical channel" subtree, or every SPA step); the "OR" nodes under "bypass the verification" represent alternative strategies, of which only one was carried through to the end.*

## 7. Unexplored avenues / possible next steps

- **Voltage glitching** on the Arduino's VCC pin (crowbar already wired on the CW-Nano) to attempt an instruction skip during verification, as an alternative to SPA.
- **Offline cracking** of the recovered hash (`05F730DB...`) with the salt `49527679`, once the firmware's hashing algorithm is identified (to check in the binary).
- Figure out what the "main entrance" mentioned in the boot message actually refers to (the normal interface via the CW-Nano's STM32?).

## Appendices

- Full ChipWhisperer notebook: `Project_Embeded_Security.ipynb`
- Raw wiring notes: see `mode_op.txt`
