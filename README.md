# ESE 123 Lab 10: Crystal & Clock

**Interactive page:** https://cad281.github.io/ese123-lab10/

All labs: [⌂ Home](https://cad281.github.io/ese123-fall2026/) · [Lecture notes](https://cad281.github.io/ese123-fall2026/lecture/) · [Lab 1: DC Power & Ohm's Law](https://cad281.github.io/ese123-lab1/) · [Lab 2: Digital Multimeter](https://cad281.github.io/ese123-lab2/) · [Lab 3: SPICE & Soldering](https://cad281.github.io/ese123-lab3/) · [Lab 4: Function Generator & Scope](https://cad281.github.io/ese123-lab4/) · [Lab 5: Capacitors & Scope](https://cad281.github.io/ese123-lab5/) · [Lab 6: Operational Amplifiers](https://cad281.github.io/ese123-lab6/) · [Lab 7: Assembly Language & Buzzer](https://cad281.github.io/ese123-lab7/) · [Lab 8: SOS in C](https://cad281.github.io/ese123-lab8/) · [Lab 9: Stopwatch & Timer](https://cad281.github.io/ese123-lab9/) · [Lab 10: Crystal & Clock](https://cad281.github.io/ese123-lab10/) · [Lab 11: ADC & USB Charger](https://cad281.github.io/ese123-lab11/) · [Lab 12: USB-C & Final Assembly](https://cad281.github.io/ese123-lab12/)

A TA-written guide for ESE 123 students: **what** you do in Pre-lab 10 and Lab 10, **why** it works, and **how** to do it step by step. The interactive page animates the real-time counter (crystal → prescaler → CNT → overflow), shows why the stopwatch loop is now quartz-accurate, runs a clock with binary seconds (real or 2048× fast), and lets you set the time with UP/DOWN/OK.

Handouts: [Pre-lab 10 & Lab 10 PDFs](https://github.com/cad281/ese123-fall2026/tree/main/handouts/lab10)

---

## What this lab is about

| You will… | Using… |
|---|---|
| (Pre-lab) else-if ladders, for loops, 24→12 h conversion, hour-setting flowchart | Text editor / MPLAB |
| Solder the 32.768 kHz crystal X1 and 10 pF capacitors C4, C5 | Soldering iron, wire loop |
| Make the Lab 9 stopwatch accurate with the RTC | `RTC_PER = 327`, prescaler ÷1 |
| Build a 24-hour clock with binary seconds on the LEDs | `RTC_PER = 59`, prescaler ÷32768 |
| Speed it up for testing, show 12-hour time, hide the leading zero | `RTC_CTRLA`, if/else |
| Set hours and minutes with the buttons | while/if, `RTC_CNT = 0` |

## Why it matters

- Code-timed loops drift by percent; a **quartz crystal** drifts by parts per million.
- **32 768 = 2¹⁵**, so fifteen divide-by-2 stages give exactly 1 Hz.
- Hardware **counters + flags** let the CPU do other work and still keep perfect time: the basis of every timer peripheral.

## How to do it, step by step

### Pre-lab

1. 24→12 h: if hour is 0 → 12; else if > 12 → subtract 12; else copy. Store in a **new** variable.
2. A for loop that repeats the two-digit hour display 60 times (~180 ms per pass).
3. Hour setting: loop until OK; UP adds 1 (23 wraps to 0), DOWN subtracts 1 (0 wraps to 23).

### Build (steps 1–9)

1. C4, C5 (10 pF), either way. Solder, trim.
2. Crystal: leads in the two holes, can flat on the board, leads **not touching**.
3. Wire loop over the can through the support holes, twist tight from the back. Solder leads and loop; trim.

### Better stopwatch (steps 10–16)

1. Open last week’s **stopwatch** project. `del_time` 2000 → 1500: it now runs fast (< 90 s to reach 99.99).
2. After `setup()` add the RTC setup from the handout: `while (RTC_STATUS) {}`, `RTC_CLKSEL = 0b00000010`, `RTC_PER = 327`, `RTC_CTRLA` as given.
3. At the end of the loop: wait while `(RTC_INTFLAGS & 0b00000001) == 0`, then write `RTC_INTFLAGS = 0b00000001`.
4. Compare with your phone (should be within ~0.1 s at 99.99). Touch the crystal and see it go wrong.

### Clock (steps 17–28)

1. New project, copy `functions.h`, type the clock main from the handout (PER = 59, ÷32768, minutes/hours on overflow, seconds on the LEDs).
2. Fast test: duplicate the `RTC_CTRLA` line, change the copy to `0b10100001` (÷16), comment out the original.
3. Save a copy, then add the 12-hour variable (your pre-lab code) and display it; hide the tens digit when it is 0.
4. TA check-off, screenshot, restore the real-speed line.

### Setting the time (steps 29–35)

1. Put your pre-lab hour-setting loop right after the RTC setup.
2. Add a `while` that keeps displaying the hours **while OK is still pressed**.
3. Add the minute-setting loop (0–59, 30 passes of the 4-digit display).
4. On the final OK: `RTC_CNT = 0;`. TA check-off; save/print your code.

## What you should observe and why

| You see… | Because… |
|---|---|
| Stopwatch now matches your phone to ~0.1 s | Each loop waits for a 328/32768 s crystal overflow |
| Stopwatch suddenly half speed | Code takes longer than 10 ms, so one overflow is missed |
| Wrong count when you touch the crystal | Your finger loads the tiny oscillator circuit |
| LEDs count 0–59 in binary | `PORTA_OUT = ~RTC_CNT & 0x3F` with active-low LEDs |
| A day passes in ~42 s | ÷16 instead of ÷32768 is 2048× faster |
| Minutes skip straight past after setting hours | You didn’t wait for OK to be released |

## Formula sheet

### Prescaler output

```
f_tick = 32768 Hz / prescale
```

**Use it when:** Working out how fast RTC_CNT counts.

**Example:** ÷32768 → 1 Hz; ÷16 → 2048 Hz; ÷1 → 32768 Hz.

### Overflow period

```
T_ovf = (PER + 1) × prescale / 32768
```

**Use it when:** Choosing PER for a stopwatch or clock. CNT counts 0…PER, so there are PER+1 states.

**Example:** PER 327, ÷1 → 328/32768 = 10.0098 ms. PER 59, ÷32768 → 60 s.

### Speed-up factor

```
speed-up = prescale_real / prescale_test
```

**Use it when:** Testing a clock quickly (step 21).

**Example:** 32768/16 = 2048 → 24 h pass in 86400/2048 ≈ 42 s.

### Crystal stopwatch error

```
real = counts × T_ovf
```

**Use it when:** Comparing the stopwatch to your phone.

**Example:** 9999 × 10.0098 ms = 100.088 s when it shows 99.99 s (0.1% slow).

### Oscillator drift per day

```
drift = tolerance × 86 400 s
```

**Use it when:** Explaining why the crystal is needed.

**Example:** ±4% → ±3456 s ≈ 58 min/day. ±20 ppm → ±1.7 s/day.

### 24 → 12 hour

```
0 → 12;  13–23 → h − 12;  1–12 → h
```

**Use it when:** Showing US-style time (step 23).

**Example:** 18 → 6, 0 → 12, 12 → 12.

### Seconds in binary on 6 LEDs

```
PORTA_OUT = ~RTC_CNT & 0b00111111
```

**Use it when:** Lighting a 1 for each set bit with active-low LEDs. 6 bits hold 0–63, enough for 0–59.

**Example:** CNT = 37 = 0b100101 → LEDs for 32, 4 and 1 lit.


## Practice questions

**Q1.** With prescaler ÷1, what RTC_PER gives an overflow closest to 5 ms?

<details><summary>Show answer</summary>

**163 (164 states → 5.005 ms)**. 5 ms × 32768 Hz = 163.84 ticks. Use 164 states → PER = 163. 164/32768 = 5.005 ms.

</details>

**Q2.** Prescaler ÷256 and PER = 127. How often does the RTC overflow?

<details><summary>Show answer</summary>

**1.0 s**. (127+1) × 256 / 32768 = 32768/32768 = 1 s.

</details>

**Q3.** A stopwatch loop is paced by a 10.0098 ms overflow. What is the real time when it displays 50.00 s?

<details><summary>Show answer</summary>

**50.05 s**. 5000 × 10.0098 ms = 50.049 s.

</details>

**Q4.** Your code inside the loop takes 12 ms but the overflow period is 10.0098 ms. Roughly how long is each loop?

<details><summary>Show answer</summary>

**≈ 20 ms**. The first overflow is missed while the code is running; the next one comes at 20.02 ms (if the flag was cleared after it). The stopwatch runs about half speed.

</details>

**Q5.** Using a ÷64 test prescaler instead of ÷32768, how much faster does the clock run?

<details><summary>Show answer</summary>

**512×**. 32768 / 64 = 512.

</details>

**Q6.** RTC_CNT = 45. Which of the six second-LEDs (bit 5 … bit 0) are lit?

<details><summary>Show answer</summary>

**bits 5, 3, 2 and 0**. 45 = 32 + 8 + 4 + 1 = 0b101101.

</details>

**Q7.** Convert 21 and 0 from 24-hour to 12-hour format.

<details><summary>Show answer</summary>

**9 and 12**. 21 > 12 → 21 − 12 = 9. Hour 0 is shown as 12.

</details>

**Q8.** How many times should a for loop repeat a 4-digit display (≈6 ms) to get about the same delay as 60 repeats of a 2-digit display?

<details><summary>Show answer</summary>

**30**. 60 × 3 ms = 180 ms; 180/6 = 30, as in step 32.

</details>


## Report & quiz guide

- **Pre-lab:** three code fragments (12-hour ladder, for loop, hour setting with wrap-around).
- **Measurements:** crystal stopwatch vs phone at 99.99 s.
- **Check-offs:** 12-hour clock; time setting. Upload neat, commented code (print to PDF if long).

<!--XQ-START-->
## Lecture notes & exam practice

Read first (from the [ESE 123 lecture notes](https://cad281.github.io/ese123-fall2026/lecture/)):

- [18. Timing: oscillators, the real-time counter & seconds display](https://cad281.github.io/ese123-fall2026/lecture/#timing): Every clock is an oscillator plus a counter. Our board uses a 32 768 Hz quartz tuning fork and the chip’s real-time counter (RTC): it counts…

### Exam-style questions for Lab 10

**Q1** (Final review Q26). Alien RTC code. How many minutes are there in an alien hour?
```
if (RTC_INTFLAGS & 0b00000001)
{
    RTC_INTFLAGS = 0b00000001;
    min++;
    if (min == 32)
    {
        min = 0;
        hr++;
        if (hr == 25) { hr = 0; }
    }
}
```


<details><summary>Answer</summary>

**32**. min resets at 32, so minutes run 0–31: 32 per hour. Hours run 0–24: 25 per day. Writing 1 to INTFLAGS clears the flag.

</details>

**Q2** (Practice Q12). Select all that are true for a crystal oscillator.It provides a high accuracy frequency referenceIt uses less power than the built-in oscillatorIt oscillates at 32768 Hz because it is easier to make crystals that oscillate at this frequencyIt oscillates at 32768 Hz because it is easier to make circuits that generate one pulse per second

<details><summary>Answer</summary>

**High-accuracy frequency reference ✔ · 32768 Hz makes one pulse per second easy ✔**. 32768 = 2¹⁵, so a 15-bit counter overflows exactly once per second.

</details>

**Q3** (Extra practice · TA-written, exam style). Prescaler ÷1, RTC_PER = 163. Overflow period?

<details><summary>Answer</summary>

**5.0 ms**. 164 / 32 768 = 5.005 ms.

</details>

**Q4** (Extra practice · TA-written, exam style). Prescaler ÷16 instead of ÷32 768: how much faster does the clock run?

<details><summary>Answer</summary>

**2048×**. 32 768 / 16 = 2048.

</details>

**Q5** (Extra practice · TA-written, exam style). RTC_CNT = 37. Which LED bits are lit (bit 5…0)?

<details><summary>Answer</summary>

**5, 2, 0**. 37 = 32 + 4 + 1 = 0b100101.

</details>

**Q6** (Extra practice · TA-written, exam style). Convert 17 h to 12-hour format.

<details><summary>Answer</summary>

**5**. 17 − 12 = 5 (PM).

</details>

<!--XQ-END-->
