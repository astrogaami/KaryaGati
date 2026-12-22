# KaryaGati

**A free, open-source Muhurtha finder for Vedic astrology (Jyotisha). One HTML file. No install, no server, no account.**

KaryaGati answers a practical question every practising astrologer and every student of Jyotisha meets daily: *"When, exactly, should this work begin?"*

You tell it the house that carries the wish (the Karyesh, for example the 10th for career or the 7th for marriage talks), and it searches the day, or the whole month, for the clock times when the rising sign and the chart of that moment support that wish. It then grades those times, ranks the best days, and hands you something you can send to a client: a calendar picture, a PDF, a WhatsApp message or calendar reminders.

## The idea in plain words

Many muhurtha tools list good and bad hours by panchanga alone. KaryaGati works the way a Jyotishi reasons at the chart level:

1. **Core layer.** The Karyesh house, the 9th (fortune) and the 11th (fulfilment) are read together. A time is a *Finisher*, a *Needle mover*, a *Delay* or a *Last resort*, depending on how well these three support each other.
2. **Strong lagna.** Among the times that pass the core layer, the one where the rising sign is strongest (a 0 to 100 score from a lagna-strength table) comes first.
3. **Exact clock times.** The ascendant is scanned every 30 seconds and the edges are refined to about a second, so you get a real window such as 6:32 to 6:33 AM, not a vague "morning".
4. **Stars and ranking.** Every time gets 1 to 5 stars, and the Month view ranks the best days #1, #2, #3 and so on, so the user knows at a glance which day and which hour is the top one.
5. **Swara.** A small L or R beside each time shows whether the Left (Iḍā) or Right (Piṅgalā) breath is active then.

Rāhu kāla, Yamaganda and Gulika are shown as warnings and used only to break ties. They never silently remove a time.

## What you can do with it

- **Day tab:** all the good times for one date, with the reasoning behind each.
- **Month tab:** scan a whole month at once, within the hours you are actually available. See the stars, the day ranking, and the best time of each day.
- **Personalize:** add a birth chart (or several, for a couple or a family) and each time is also tested against the native's chart. A time passing for everyone gets a double tick.
- **Share:** export the month as a picture or a PDF, copy a day for WhatsApp, or add the times as calendar events with reminders.
- **Remedy cards:** ready-to-use cards for the chosen time (Vishnu Sahasranama, music, lamp direction) and a Sarvatra Pooja page, with prayers in several Indian languages.
- **See the rules:** every rule is listed inside the app in technical wording and in plain language, and each is labelled **Classic** (from the texts) or **Research** (the author's own experimental rules), so you always know what you are relying on.

## Who benefits

**Practising astrologers** get a repeatable, explainable way to pick muhurthas, with output that is ready to give to a client. The reasoning is written out, so you can disagree with it, which is the point.

**Students and researchers** can read the code and the rule list to see exactly how a muhurtha was graded, change a weight, and test their own idea. The grading rules sit in one place (configuration blocks such as the star scale, the lagna bands, the swara rule), so experiments are small edits, not rewrites.

**Families and individuals** can choose a good time for a naming ceremony, a griha pravesha, a new job or a first payment without waiting for an appointment, and can include several family members' charts.

**Tool builders** get a self-contained, dependency-light reference for an ephemeris, ascendant scanning, divisional signs and the grading logic in plain JavaScript.

## Getting started

1. Download `KaryaGati.html` and open it in any modern browser (desktop or phone).
2. Paste a chart header exported from JHora (place, date, time, time zone, ayanāṁśa and planet lines), or use the "Now" mode where the built-in engine computes the sky alone.
3. Pick the Karyesh house, then use the Day tab or scan a month in the Month tab.

Everything is computed on your own device. Nothing about your clients is sent anywhere. The only things that need internet are the optional place search and one image-export library.

## How accurate is it?

KaryaGati computes the planets and the ascendant with its own embedded ephemeris (ported from the AbhayaHora engine and checked against the Swiss Ephemeris), Lahiri ayanāṁśa, and the JHora convention for sunrise and sunset. On one sample chart for Hyderabad, its sunrise was within 2 seconds of JHora, its sunset matched to the second, and its tithi was within 0.1% of JHora's. Please test it on your own charts and open an issue if you find a difference. That is how it gets better.

## Honest limits

- KaryaGati supports judgement, it does not replace it. A graded time is a good candidate, not a guarantee.
- Rules marked **Research** are experimental. Read them before relying on them.
- It is a tool for Jyotisha practice and learning. It gives no medical, legal or financial advice.

## Contributing

Issues, test charts, corrections and ideas are welcome, especially: charts where you disagree with a grade, differences from JHora or another ephemeris, new languages for the remedy cards, and clearer plain-language wording for rules. When you change a rule, please say whether it is Classic or Research and keep the rule in the configuration block, not hard-coded in the screen code.

## License

Released under the MIT License, free to use, copy, modify and share, including commercially, with the copyright notice kept.

Copyright (c) 2026 Astrogaami

## About

Built by **Astrogaami**, an original Jyotisha research and publishing platform: tools, papers and teaching material.
Website: [www.astrogaami.com](https://www.astrogaami.com) · Email: astrogaami@gmail.com

*Śrī Lakṣmīnārāyaṇa kaṭākṣa siddhirastu.*
