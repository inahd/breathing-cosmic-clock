# Breathing cosmic clock

A single-file web page that runs many traditional Indian time-wheels side by side
(breath clocks, half-watch clock, tithi and star rings, the vāstu board, Nityā wheels)
for Montreal and Ujjain, with day views for London, New York and Bucharest.

Open `index.html` in a browser, or view the published page on GitHub Pages.

Every part carries an evidence label: **stated** (a source text says it),
**fits** (our reading that matches), **speculative / lead** (our assumption).
Leads and fits are not proven. The page shows shared dials and couplings that
the texts state, not newly discovered links.

The **Sciences** tab shows, for the moment on the clock, what each Vedic science
(jyotiṣa, āyurveda, svarodaya, haṭhayoga, Arthaśāstra, tantra, vāstu, dharmaśāstra)
says, each line labelled stated or our reading, with its verse. It also covers
the seasons and yearly doṣa cycle (Aṣṭāṅgahṛdaya), farming days and two rain-forecast
rules (Kṛṣi-Parāśara, Bṛhatsaṃhitā 21), star natures (Bṛhatsaṃhitā 97), household-rite
windows (Āśvalāyana and Āpastamba gṛhyasūtras) and the day watches of rāgas
(Saṅgītaratnākara 2.2), plus tithi and karaṇa lords, wedding and temple-installation
stars (Bṛhatsaṃhitā 59, 98-99), tree planting (Bṛhatsaṃhitā 54), Āṣāḍha rain watches,
what a śrāddha brings (Viṣṇusmṛti 78), daily āyurveda regimen and nasya times,
play times (Nāṭyaśāstra 27) and the townsman's day (Kāmasūtra 1.4). An "Everyday" group
adds plain daily rules: what to eat this season (Aṣṭāṅgahṛdaya Sū. 3), meal timing
(Manusmṛti 4.62), the next ekādaśī fast (Garuḍapurāṇa 1.125), travel days and the
barred direction for the weekday, haircut days, oil, tooth-stick and meat days
(Nāradapurāṇa 1.56), rain signs in summer and the rains (Bṛhatsaṃhitā 28), ghaṭī and
muhūrta time (Sūryasiddhānta 1.11-12) and the house-room plan (Nāradapurāṇa 1.56.585-587).

The **Natal** tab puts a birth moment on the clock beside the moment on the scrubber.
It holds no birth data: you make a natal file on your own computer with
`natal_clock.py` (atlas-research, `projects/natal_clock01`) from a private profile, then
load it in the tab. The file stays in your browser (local storage) and the "Forget it"
button removes it. The tab shows your tārā, Vimśottarī and Yoginī daśā at the scrubbed
moment, every system's reading at birth and now, the stated rules that make one science
read another's birth slot (tārā count in vāstu and āyurveda, the birth syllable), the
dates when the wheels return to the birth slots, and pink birth marks on the wheel.
Keep natal files out of this public repository.

The data is precomputed. This copy cannot calculate other places or dates.
