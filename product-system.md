# Today's Roll

## Overview
Today's Roll is the daily product unlock system for DICE.

Each day, the system rolls 1 product from the current seasonal Six.
Only that product is available to purchase for the next 24 hours.

Important:
- The result can repeat.
- The same product can be active on consecutive days.
- The system is not required to avoid duplicates.

## Core Rule
At any given time, exactly 1 product from The Six is active for sale.
The other 5 remain visible but unavailable.

## User Experience Goals
- encourage daily return visits
- create anticipation
- make product access feel scarce and controlled
- give the site a ritual-like daily behavior

## Logic
Daily schedule:
- once every 24 hours, run the roll
- randomly choose 1 of the 6 products for the active season
- mark that product as available
- mark the other 5 as unavailable
- store the result in the database
- show it on the homepage and Today's Roll page

## Optional Enhancements Later
- countdown to next roll
- animation showing the roll reveal
- email or SMS reminder for roll changes
- archive of previous roll history

## Technical Requirements
The system should be:
- deterministic in storage after roll execution
- easy to override manually in admin
- testable
- timezone-aware
- safe if the scheduled job fails

## Admin Notes
Allow manual override for:
- active season
- today's active product
- emergency disable
- scheduled roll rerun
