# Changelog

## Revision 1.2 (12/12/2026)

- Added vanilla DeHackEd `Text` replacements for quit game prompt messages to improve compatibility with source ports that don't support the corresponding BEX mnemonics (`QUITMSG1` - `QUITMSG14`).
  - These replacements are only included in the main distribution, and are omitted from the DOS-compatible version.
- Added `M_MISC` translation (Lain-lain Tetapan Game).
- Added `M_CHATM` translation (Teks Perbualan; duplicate of `M_CHAT`)
- Changed the Doom 1's ENDOOM translation slightly.
- Fixed LZDoom's Unholy Massacre difficulty option graphic (`M_EXTR`) missing the period at the end.
- Added translations for menu graphics used in ZDaemon and Odamex.
  - These graphics use title case instead of full uppercase, and the default Doom font instead of Odamex's font.
  - String translations for these ports have yet to be implemented.
- Removed all graphic lumps used only in non-DOS source ports from the WAD files inside the DOS-compatible distribution.
- Removed DeHackEd/BEX mnemonics not known to be supported by DOS-compatible source ports from the WAD files inside the DOS-compatible distribution.

## Revision 1.1 (20/11/2026)

- Changed the level name of Doom II MAP04 from "Titik Fokus Serangan" to "Titik Fokus".
- Added blank "You Are Here" graphics to the SIGIL Compat localization WADs.

## Revision 1 (16/11/2026)

Initial release!
