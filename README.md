# bezuj

Clock page CLK2612221555B, published 2026-12-22 15:55 UTC.

bezuj plans rehearsals for amateur and semi-professional choirs. It builds the weekly run sheet from the repertoire, the available singers, and the room, so the conductor spends the evening on the music instead of on logistics.

## What it does

Each piece in the programme is entered with its length, its voicing, and the sections that carry the hardest passages. bezuj then lays out a rehearsal plan that moves from warm-up to sectionals to full run-throughs, allocating minutes in proportion to how much work each piece still needs.

Attendance matters as much as repertoire. bezuj tracks which singers are available for each part of the evening and proposes splits when a section is thin. It will not schedule a sectional that only one singer can attend, because a solo rehearsal of a four-part chorale teaches very little.

## Installation

bezuj is a lightweight application with a single configuration file and a local database. Install it on the laptop the music director already uses, and invite the section leaders to read the generated sheets from a shared folder rather than from the application itself.

    bezuj setup --choir ./maple-street-choir
    bezuj roster import --file ./singers.csv

## Quick start

Add a piece to the programme and ask for the plan for the next rehearsal:

    bezuj piece add --title "Ave verum" --length 4m20s --voicing SATB
    bezuj plan --next --minutes 90

The plan prints each block with a start time, the pieces it covers, and the sections that must attend. Blocks marked with a double asterisk need a specific voice part, which is useful to check before sending the sheet out.

## Tessitura and warm-up

Each singer carries a comfortable range, and bezuj compares it with the tessitura of each passage in the score. Passages that sit high for a long stretch are flagged and placed early in the session, when voices are fresh, and warm-up exercises are chosen to prepare exactly those registers.

The warm-up library is short by design. bezuj picks five to eight minutes of exercises that match the tessitura of the evening's music, rather than running the same routine every week until nobody listens to it.

## Sectionals and splits

When a sectional is scheduled, bezuj groups singers by part and suggests a room, a leader, and a target passage. If a part has fewer than three people available, it proposes combining two parts for a short block and explains the trade-off on the sheet. The music director can approve or edit every suggestion before it reaches the choir.

## Commands

`bezuj piece add` registers a piece. `bezuj roster import` loads singers and their availability. `bezuj plan` builds the run sheet for a rehearsal. `bezuj absent` records an apology and rebalances the plan. `bezuj export` writes the sheet as a printable page for the riser cards.

## Troubleshooting

If the plan leaves out a piece you expected, check that its voicing matches the roster abbreviations exactly. A piece marked as TTBB will be skipped for a choir whose roster only lists SATB, and the sheet will say so at the bottom.

If the timings look unrealistic, the piece length is probably entered from a full recording rather than from the performing edition. Edit the length to match the score you actually rehearse from.

## Design notes

bezuj is meant to protect the rehearsal from its own administration. It keeps the arithmetic of minutes and absences out of the conductor's head, and it leaves every musical decision where it belongs. The sheets are plain text so they survive being printed on a photocopier in a church hall.

## Licence

Free for non-commercial choirs. The programme files and singer records belong to the choir, and the tool does not retain copies outside the folder you choose.
