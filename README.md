# Falkbuilt Millwork Redline

Drop a millwork drawing set (PDF) and get back a redlined PDF for Bluebeam, checked against the
millwork team's rules that can be read from the drawing text. Everything runs in the browser:
the PDF is never uploaded.

Live: https://basadesignstudios.github.io/millwork-redline/

- `index.html` – the whole tool (built from the millwork-redline-free project)
- `ocr/eng-traineddata.wasm` – English OCR model, used for sets whose text was exported as linework

Results are a first pass for the millwork reviewer, not a full review.

## Rule set

Checks follow the millwork team's Falkbuilt Redline Rule Set v7.1 (29Jul25 handle catalogue), reviewing millwork sheets only, one elevation at a time. Rules that need someone to read the drawing are listed on the results page as a by-eye checklist.

## Fonts

The page embeds free, open-licence fonts: [Jost](https://github.com/indestructible-type/Jost) (in place of Futura) and [Sacramento](https://fonts.google.com/specimen/Sacramento) (in place of Garris), both under the SIL Open Font License 1.1.

## Updating the rules

The checks take their note wording, severities, standard handles, core thicknesses and project
exceptions from the millwork team's **Falkbuilt Redline Rule Set** workbook. When the team updates it:

1. `python3 tools/import_ruleset.py path/to/Falkbuilt_Redline_Rule_Set.xlsx` (writes `src/ruleset.js`)
2. `MR_ACCESS_CODE=<access code> BRAND_DIR=brand node build.mjs` (the rules are encrypted with the code; testers enter it once per browser)
3. `node test/rules-v71.mjs` (all passing), then copy `dist/millwork-redline.html` to the site repo as `index.html` and push.

Project exceptions added to the workbook's Project Exceptions tab show on the redline in blue with the
reason, or are dropped when "Show on redline?" is No. The workbook itself isn't published; only the
exported rule data is bundled into the page.

## Access code

The rule set, the checks and the by-eye checklist are encrypted in the page (AES-GCM, key from the
access code via PBKDF2) and only unlock in the browser after the code is entered. The public page
and this repository carry no rule wording. To change the code, rebuild with a new `MR_ACCESS_CODE`
and republish; testers then enter the new code.

## Deep check

On the claude.ai version of the tool (https://claude.ai/artifact/QpvG4i1PWXNTZ9UR1b2BHW), signed-in users can run a
deep check: Claude reviews each millwork drawing with the millwork team's own skill on the viewer's own Claude
account (free accounts work, within their plan's limits). Its markups are tagged "Redline App (Claude)". This
page links there; it can't call Claude itself. The skill text is bundled into the locked part of the page.
