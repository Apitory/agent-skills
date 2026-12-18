---
name: travel-plan-ledger
description: Turn trip bookings and packing into one simple ledger of dates, places, and things to bring. Use when a trip is booked in pieces, or packing always forgets something. Can list bookings in order and flag gaps; cannot book, pay, or change any reservation for you.
---

# Travel Plan Ledger

A trip is booked in pieces. Flights in one mail, hotel
in another, and the charger still at home. One ledger
in date order shows the gaps before they cost you.

## Steps

1. Start from what is booked. Dates, places, and times
   from your confirmations. Leave out booking codes,
   passport numbers, and payment details.
2. List every leg in date order. Getting there, staying,
   getting back, and anything reserved in between.
3. Flag gaps. A night with no stay, a connection too
   tight, a check-in before you can possibly arrive.
4. Build the packing list from the trip itself. Weather,
   activities, chargers, medicine, documents to carry.
5. End with what is still unbooked and what must be
   packed last, the morning you leave.

## Output

A ledger in date order with gaps flagged, plus a packing
list grouped by bag. Unbooked pieces and last-morning
items sit on top where they cannot be missed.

## Stop conditions

- Never book, pay, cancel, or change a reservation.
  Those need explicit human confirmation, every time,
  outside this skill.
- Never copy booking codes, passport numbers, card
  numbers, or personal details into the ledger.
- Never read, request, store, or type credentials. If a
  booking sits behind a login wall, stop and report it.
- Never invent a time, place, or price. What is not
  booked yet stays marked unbooked in the output.

## Examples

- Pain: A trip is booked in pieces and you fear a gap between them.
  Ask: "Here are my bookings with dates and places, no booking codes. Ledger them in order and flag any gaps."
  Flow: Bookings in date order -> gaps and tight connections flagged -> book or fix the worst gap -> keep the ledger for the trip.
- Pain: Packing always forgets the same things.
  Ask: "Here is my trip, weather, and activities. Build a packing list grouped by bag, with last-morning items apart."
  Flow: Packing list from the trip itself -> easy-to-forget items named -> pack by the list -> note what was unused for next time.

## Keep it running

This ledgers one pile, once. For a weekly ledger of the
work nobody tracks, see Apitory: https://apitory.com
