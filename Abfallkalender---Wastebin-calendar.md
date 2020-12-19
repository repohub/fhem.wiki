## Abfallkalender / Wastebin calendar
Goal of this section is to show garbage collection information in my FTUI instance:<br><br>
![FTUI screenshot of wastebin](https://github.com/repohub/fhem/raw/main/wiki_pictures/fhem_waste.png)

Gimmicks are time until day of collection as bubble and on day of collection change background colour.

### Helper script
First of all we need ics or calendar data to show the garbage collection date. I did not wanted to use google calendar or similar as I need my privacy. Therefore I collect the data directly from the garbage collection companies in Berlin called BSR and ALBA. Unfortunately there pages do not provide the data directly, but with some tricks the ics files can be downloaded. Please see the script [abfall2ics_public.sh](https://github.com/repohub/fhem/blob/main/helper_scripts/abfall2ics_public.sh) directly for further step by step information.

### fhem.cfg
Next step is adding the calendar information to fhem.

`define AbfallAlba Calendar ical file /tmp/alba.ics 86400` ([info](https://wiki.fhem.de/wiki/Calendar))

`define albaABFALL ABFALL AbfallAlba` ([info](https://wiki.fhem.de/wiki/ABFALL))<br>
`attr albaABFALL calendarname_praefix 0`<br>
`attr albaABFALL date_style date`<br>
`attr albaABFALL delimiter_reading |`<br>
`attr albaABFALL delimiter_text_reading  und `<br>
`attr albaABFALL stateFormat next_text in next_days Tag(en)`<br>
`attr albaABFALL weekday_mapping Sonntag Montag Dienstag Mittwoch Donnerstag Freitag Samstag`<br>

`define trigger_albaABFALL at *00:10:00 set albaABFALL update` (This trigger is necessary to update)

and similar for BSR:<br>
`define AbfallBSR Calendar ical file /tmp/bsr.ics 86400`<br>
`define bsrABFALL ABFALL AbfallBSR`<br>
`attr bsrABFALL calendarname_praefix 0`<br>
`attr bsrABFALL date_style date`<br>
`attr bsrABFALL delimiter_reading |`<br>
`attr bsrABFALL delimiter_text_reading  und `<br>
`attr bsrABFALL stateFormat next_text in next_days Tag(en)`<br>
`attr bsrABFALL weekday_mapping Sonntag Montag Dienstag Mittwoch Donnerstag Freitag Samstag`<br>
`define trigger_bsrABFALL at *00:10:00 set bsrABFALL update`<br>

## FTUI
