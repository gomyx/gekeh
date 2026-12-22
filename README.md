# gekeh

iCalendar validation tool: gekeh checks `.ics` files for the errors that make calendar applications drop or shift events.

## Silent failures

Calendar clients rarely explain themselves. An event with a malformed line simply does not appear, and a time without a zone is interpreted wherever the reader happens to be. Both are common in hand rolled feeds from booking systems and internal tools.

## Usage

```sh
gekeh invite.ics
gekeh --client outlook,apple feed.ics
gekeh --expand 2025-01-01..2025-03-01 series.ics
```

A web address is not accepted; download the feed first.

## Structural checks

- Lines must end with CRLF and be folded at 75 octets.
- Every event needs a unique identifier and a timestamp.
- Commas, semicolons and newlines in text must be escaped.
- Each `TZID` referenced must be defined in the file.
- End must not precede start.

Folding counts bytes and not characters, and splitting a multibyte character in half is a mistake that only shows up for some names.

## Recurrence

Repeating rules are where intent and result drift apart. A monthly meeting on the 31st silently skips short months, and a weekly series defined in UTC moves by an hour when local clocks change. `--expand` lists the actual occurrences in a window with their local times, so you can see the skips and shifts.

## Exceptions

Moved and cancelled instances refer to the original start by `RECURRENCE-ID`. If that value does not match any generated occurrence, clients show a duplicate or ignore the change, and gekeh reports the orphan.

## Client profiles

The standard permits things that particular applications handle badly. Profiles add warnings for known cases, and each warning names the behaviour observed.

## Updating events

A changed event is only applied if its sequence number is higher than the one already stored. Given the previous version with `--previous`, the tool checks that identifiers are stable and that edited entries were bumped. Regenerating identifiers on each export is the classic cause of duplicated calendars.

## Fixing

`--fix` repairs folding, line endings and escaping. It never invents time zones.

## Exit status

0 valid, 1 problems found, 2 not a calendar file.

## Privacy

Summaries and attendee addresses are omitted from output when `--anonymous` is set, which makes a report safe to attach to a bug ticket.

## Feeds with many events

Large subscription feeds are summarised by rule, showing how many entries are affected and the first three examples, so one systematic export bug does not produce a thousand lines. `--all` lists every occurrence.

## Testing a generator

Add it to the tests of whatever produces your invitations and fail on any error. Generate cases that include accented names, long descriptions, an all day event and a meeting spanning a clock change, since those are where most faults hide. All day events use date values with an exclusive end, a detail often off by one.

## Installing

It is pure Python and ships with no time zone data of its own, using the system database for expansion.

## Attachments

Inline attachments encoded into the file can make an invitation too large for some mail gateways, and their size is reported.
