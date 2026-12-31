# Time Signal Decoder v1.1.4 — Technical documentation

## Quick reference

| Decoder | VFO | Tune preset | Internal processing | Time zone |
|---|---|---|---|---|
| DCF77 AM | 77,500 Hz | AM, 3,000 Hz | 50 Hz IQ low-pass filter, envelope | CET / CEST |
| DCF77 PSK | 77,500 Hz | AM, 3,000 Hz | 1,250 Hz IQ low-pass filter, PLL, PRN correlation | CET / CEST |
| MSF60 | 60,000 Hz | AM, 1,000 Hz | 50 Hz IQ low-pass filter, envelope, A/B windows | GMT / BST |
| ALS162 / TDF | 162,000 Hz | AM, 1,000 Hz | 1,250 Hz IQ low-pass filter, PLL, phase pattern | CET / CEST |
| RBU | 66,667 Hz | AM, 1,000 Hz | 1,250 Hz IQ low-pass filter, 400 Hz FIR, dual-tone detection | MSK, UTC+3 |


Five decoders cover four transmitters. Only the two DCF77 paths run in parallel. Internal cutoffs are one-sided. A 50 Hz low-pass filter on I and Q covers approximately −50 to +50 Hz around the carrier.


### Starting reception


Open Plugins > IF > Time Signal Decoder in SDR# 1922. Start reception and select a Tune button. Keep the panel open. Allow three minutes for two complete time codes.



Locked requires two valid time codes exactly 60 s apart. For DCF77, MATCH confirms both AM and PSK have locked and agree. High PRN correlation alone does not establish PSK lock.


### Page guide


02  DCF77 AM and fields    /    03  DCF77 PSK    /    04  MSF60    /    05  ALS162


06  RBU tones    /    07  RBU time code    /    08  Shared parameters


### Version and test status


v1.1.4 updates the name and VDK paths. Decoder logic is unchanged from v1.1.3. Automated tests passed on v1.1.4. Live Airspy HF+ results come from earlier versions. Detection thresholds describe software behaviour and do not guarantee receiver sensitivity.


## 1. DCF77 AM

| Parameter | Value in v1.1.4 |
|---|---|
| Tuning | 77.5 kHz carrier. Tune sets the centre frequency to 82.5 kHz. |
| Detection | Carrier attenuation. Envelope √(I² + Q²) sampled 200 times per second. |
| Bit 0 | Nominally 100 ms. Accepted range 70–130 ms. |
| Bit 1 | Nominally 200 ms. Accepted range 170–230 ms. |
| Decision | 275 ms after pulse onset. Other pulse widths are invalid. |
| Minute marker | No pulse at second 59. Pulse starts are 1,925–2,075 ms apart. |
| Time code | 59 positions, 0–58. Binary-coded decimal (BCD), least significant bit first. |
| Leap second | Bit 19 signals a pending leap second. |
| PSK assistance | AM supplies a minute boundary. PSK decodes time and checks parity independently. |
| Earlier live test | Airspy HF+, RAW, 2,000 Hz bandwidth. Both AM and PSK locked. |


### 1A. Shared DCF77 and ALS162 fields


| Positions | Meaning and checks |
|---|---|
| 0 | Must be 0. PSK normalises its minute marker before this check. |
| 17 and 18 | Exactly one set. Bit 17 selects CEST (UTC+2), bit 18 CET (UTC+1). |
| 20 | Start of time information. Must be 1. |
| 21–27 | Minute, 00–59 |
| 28 | P1, even parity over 21–28 |
| 29–34 | Hour, 00–23 |
| 35 | P2, even parity over 29–35 |
| 36–41 | Day of month |
| 42–44 | Weekday, Monday 1 through Sunday 7 |
| 45–49 | Month |
| 50–57 | Year, 00–99 |
| 58 | P3, even parity over 36–58 |

## 2. DCF77 PSK

| Parameter | Value in v1.1.4 |
|---|---|
| Signal | Phase-modulated pseudorandom sequence. The test model applies ±15.6° from 200 ms after each second boundary. |
| Chip timing | 77,500 / 120 = 645.8333 chips/s. Each chip lasts 1.5484 ms. |
| Sequence | 512 chips per second, spanning about 792.77 ms. The 9-bit shift register starts at 0 and uses feedback mask 0x110. |
| Local reference | Chip 0 maps to +1 and chip 1 to −1. Samples are taken at chip centres. |
| Correlator | 4,000 samples/s, 3,172-sample window. Each step tests 20 offsets from 0 to 19 samples at 0.25 ms intervals. |
| Acceptance | Sum of squares of 512 phase values > 2, absolute correlation sum > 40 and absolute normalised correlation ≥ 0.38. |
| Timing | Search resumes 980 ms after detection. Synchronisation resets after 1,030 ms without a new detection. |
| Without AM | During acquisition, ten consecutive correlations of the same sign identify the minute start. |
| With AM | For up to 10.030 s, ten PSK symbols are evaluated within ±30 ms of their expected times. Absolute vote sum ≥ 8 requires at least nine of ten signs to agree. |
| Polarity | Normal or Inverted relative to the test reference. Inverted polarity is corrected automatically. |
| Time code | Seconds 0–9 form the marker. Second 59 must be 0. See table 1A for date, time and P1–P3. |
| PRN Corr. | Absolute correlation of the last accepted sequence as a percentage. This does not measure bit accuracy. |
| AM + PSK | MATCH requires both clocks locked with identical UTC offsets and at most 1 s difference. Other states are MISMATCH, AM only, PSK only and Pending. |
| Clock priority | AM takes priority when both paths lock. PSK drives the display when only PSK locks. |
| Earlier tests | Live reception showed inverted polarity, 95–96% PRN and MATCH. The combined test file yielded 100% PRN. |


The leap-second indicator uses the pulse decoder. A PSK-only lock provides no separate leap-second warning.


## 3. MSF60

| Parameter | Value in v1.1.4 |
|---|---|
| Tuning | 60.0 kHz carrier, 65.0 kHz centre frequency. |
| Minute marker | Second 0. Nominal 500 ms carrier interruption, accepted from 440 to 560 ms. |
| Data seconds | 1–59. The initial 100 ms interruption may extend. The continuous initial dip must last 70–340 ms. |
| A bit | Nominally 100–200 ms. Measurement from 120 to 180 ms, excluding the endpoint. |
| B bit | Nominally 200–300 ms. Measurement from 220 to 280 ms, excluding the endpoint. |
| Decision | 12 samples per window. 0–2 low samples give 0, 10–12 give 1 and 3–9 invalidate the pair. |
| Readout | 575 ms after pulse onset. The display shows A followed by B. |
| Fixed sequence | A52–A59 must equal 01111110. |
| Time zone | B58 = 0 selects GMT (UTC+0). B58 = 1 selects BST (UTC+1). |
| Validation | Four odd-parity groups. All 59 pairs must be valid. |

| Data on A, most significant bit first | Parity on B |
|---|---|
| Year 17–24 | B54 covers A17–24 |
| Month 25–29 and day 30–35 | B55 covers A25–35 |
| Weekday 36–38, Sunday 0 to Saturday 6 | B56 covers A36–38 |
| Hour 39–44 and minute 45–51 | B57 covers A39–51 |

## 4. ALS162 / TDF

| Parameter | Value in v1.1.4 |
|---|---|
| Tuning | 162.0 kHz carrier, 167.0 kHz centre frequency. |
| Demodulation | Residual PLL phase at 4 kHz. The decoder compares both polarities against a triangular phase template. |
| One element | Phase rises from 0 to +1 rad in 25 ms, falls to −1 rad in 50 ms and returns to 0 in 25 ms. Total duration 100 ms. |
| Bit 0 / bit 1 | One 100 ms element / two consecutive elements totalling 200 ms. |
| Template score | 20 points per element at 5 ms intervals. Absolute dot product divided by 6.6. |
| First element | Score > 0.76 and previous window score < 0.35. |
| Second element | Score > 0.60 gives bit 1. Otherwise bit 0. |
| Retrigger delay | 176 steps of 5 ms after detection, totalling 880 ms. |
| Pulse reconstruction | 20 or 40 low samples. Pulse classification and time fields then follow DCF77 AM (table 1A). |
| Minute marker | No time pulse at second 59. Pulse starts are 1,925–2,075 ms apart. |
| Leap second | Bit 1 or 2 triggers a single warning. The display does not distinguish positive and negative adjustments. |
| Checks | P1–P3, valid date and weekday. No additional check of the French bit-weight field at positions 3–6. |

## 5. RBU

| Parameter | Value in v1.1.4 |
|---|---|
| Carrier | 66⅔ kHz. SDR# tunes to 66,667 Hz with a centre frequency of 71,667 Hz. |
| Modulation | Phase-modulated tones. The test model uses a modulation index of 0.698 rad. |
| IQ filter | 81-tap symmetric sinc FIR with a Blackman window at 4 kHz. Design cutoff ±400 Hz. Group delay 40 samples (10 ms). |
| Detection | The complex mean over 80 ms estimates the local carrier. Projection onto the perpendicular component combines both sidebands. |
| Bit 0 | 100 Hz, 8 cycles in the measurement window. |
| Bit 1 | 312.5 Hz, 25 cycles in the measurement window. |
| Symbol duration | 100 ms, 10 symbols/s. The model uses 10 ms unmodulated, 80 ms tone, 5 ms unmodulated and 5 ms carrier off. |
| Power | Goertzel over 320 samples, 12.5 Hz spacing, bins 8 and 25. |
| Noise reference | Mean power at 75, 125, 287.5 and 337.5 Hz. |
| Tone meters | Exponential averaging factor 0.05 per symbol. Each meter shows 10 log₁₀ of mean tone power divided by mean noise power. |
| Timing recovery | 20 alignments spaced 5 ms apart. Each history value becomes 0.96 times its previous value plus ln(1 + strongest tone power / noise). Correction limited to ±5 ms every 10 symbols. |
| Bit decision | Score = (P₁ − P₀) / (P₁ + P₀ + 2N). Positive gives 1, negative gives 0. Invalid if absolute score < 0.12 or peak power < 1.5 × noise N. |
| Graph | (P₁ + N) / (P₁ + P₀ + 2N). Near 0, 100 Hz dominates. Near 1, 312.5 Hz dominates. |

## RBU • Time code

| Parameter | Value in v1.1.4 |
|---|---|
| Second pattern | Positions 0 and 1 carry A and B. Positions 2–8 normally carry 0 and position 9 carries 1. At second 59, positions 7 and 8 also carry 1. |
| Minute marker | 0000011111 across the boundary. At least 9 of 10 signs must match, with a weighted score > 4.5. Signs at 4, 5 and 9 must be negative, positive and positive. First pair 11. |
| Error tolerance | Wrong fixed symbol +2, correct −1, minimum 0. Reset at 16. Invalid data pairs prevent minute validation. |
| Time zone | Fixed MSK (UTC+3), independent of received ΔUT bits. |
| Earlier live test | Locked and Passed at 23:08:12 MSK. Tone readings of 11.3 dB and 4.2 dB were instantaneous values. |


### 5A. RBU fields and even parity



A and B denote the first and second data symbols of each second. Time fields are transmitted most significant bit first.


| Checked group | Parity bit |
|---|---|
| B18–25, first part of truncated Julian day | B49 |
| B26–33, second part of truncated Julian day | B50 |
| A18–24, time difference | B53 |
| A25–32, year | B54 |
| A33–37, month and A38–40, weekday | B55 |
| A41–46, day | B56 |
| A47–52, hour | B57 |
| A53–59, minute | B58 |


The calendar check uses the date and weekday from A. The decoder checks the parity of the Julian day field without converting it separately to a calendar date.


## Shared technical parameters

| Component | Setting |
|---|---|
| Platform | C#, .NET 10 Windows, WinForms, SDR# 1922. SDRSharp.TimeSignalDecoder.dll, assembly version 1.1.4.0. |
| Input | IIQProcessor via ProcessorType.PreIF. Tuned complex IQ before the SDR# channel filter. Minimum input rate 4,000 samples/s. |
| Auto selection | ±35 Hz around each of the four VFO frequencies. This selection tolerance does not guarantee acquisition. |
| Tune button | Selects AM, sets the centre 5,000 Hz above the VFO, selects Auto and enables decoding. |
| Filters | Separate second-order IIR low-pass filters on I and Q, Q = 0.707. Narrow branch 50 Hz, wide branch 1,250 Hz. |
| Internal rates | Wide IQ branch at 4,000 samples/s. Envelope and decisions at 200/s (5 ms). Ring buffer of 32,768 slots, 32,767 usable, about 8.19 s. |
| Data transfer | DSP writes to the ring buffer. The panel reads and decodes every 40 ms. A buffer gap, retune or mode change resets sync. Waiting for IQ appears after 26 empty ticks (nominally 1.04 s). |
| Pulse thresholds | DCF77 AM, MSF60 and reconstructed ALS pulses use 200 values (1 s), updated every 100 ms. High level near percentile 75, low near percentile 4. Rise limited to 2% of the level difference per update. |
| Hysteresis | Low level must be below 70% of high. A dip starts below 42% and ends at or above 58% of the normalised range. |
| Pulse timing | New edge after at least 825 ms. Normal spacing 925–1,075 ms. DCF77 AM and ALS162 allow a separate minute gap. |
| Carrier PLL | Second order. Proportional gain 0.0025, integral gain 0.000002. Frequency limited to ±0.07 rad/sample (about ±44.6 Hz at 4 kHz). Phase correction stops below 4% of mean power or below 10⁻¹⁸. |
| Measurements | Est. SNR = 10 log₁₀ of mean power divided by estimated envelope variance. Averaging factors 0.01 for amplitude and 0.001 for power, noise and phase variance. Phase is RMS residual phase in degrees including modulation. Both readings are indicative. |
| Time validation | BCD, range, weekday, date and parity. Two-digit years map to 2000–2099. Locked requires consecutive valid time codes exactly 60 s apart in absolute time. |
| Display | HH:mm:ss, English weekday and date, time zone, status, pulse indicator, 4 s graph and 60 cells in six rows. RBU and MSF show two bits per cell. |
| Limits | The clock follows received signals. Windows time is unchanged. An unusual leap minute may require resynchronisation. |


### Source archive


backups/TimeSignalDecoder-v1.1.4.zip


SHA-256  91C205848FD6F323D0D9E6A5091E09FC92BB956BDC5C0BA86030B49382736AF3

