# ARC Pro — Airline Refund Calculator

**Where refunds get faster.**

ARC Pro is a Windows desktop app that calculates airline ticket refunds and types the refund commands into your GDS for you. It was built by **Raza A. Butt** for Matchless Aviation Services (MAS), Lahore.

**Current version: 3.1.27**

## Download

Get the latest `ARC_Pro.exe` from the [Releases page](https://github.com/darkking120/arc-releases/releases/latest).

No install is needed. Download the file and run it. Windows or your antivirus may warn about a new, unsigned program; choose "Run anyway" if you trust the source.

## What it does

- **Refund calculation:** enter fare and taxes paid and used, plus the cancellation fee, and get the refund per tax and in total.
- **Paste a ticket:** paste a Galileo or Amadeus ticket and ARC fills in the fare and taxes, including the XT breakdown, exchange tickets and tax lists that wrap across lines.
- **IT fare tickets:** when the ticket shows `IT` instead of a fare, ARC asks for the basic fare and shows the total for you to confirm.
- **Tax counts:** the Tax Paid, Tax Used and Refund Taxes headers show how many taxes each table holds.
- **Total checks:** after a paste, ARC compares what it read with the ticket's own figures (printed tax amounts, TOTAL, and TOTALTAX on the Amadeus TWD/TAX screen) and warns you if a tax looks missing.
- **Amadeus automation (TRFT):** reads the TRFT screen and sends the TRFU commands to keep, adjust or remove each tax.
- **Galileo automation (TRNE / TRNTAX):** reads the Galileo screens and types the refund commands.
- **Currencies:** PKR (whole units), CAD and USD (with cents).
- **Reports:** save a refund report as text and import it again later. The report remembers its currency.
- **Updates:** *Check for Updates* tells you when a newer version is out, and *Download Update* opens the releases page.

## Using ARC

1. Choose the currency.
2. Enter the fare, or use the paste button to read a ticket. For an IT ticket, enter the basic fare when asked, then paste the tax screen (for example `TWD/TAX` in Amadeus).
3. Check the taxes paid and used, and enter the cancellation fee.
4. Read the refund summary, or open the Amadeus or Galileo automation to send the commands.

Keep the GDS window open and in front while the automation runs. Move the mouse to a screen corner to stop it.

The command automation works in whole units. In CAD and USD, if an amount has cents, ARC asks before it continues.

## Building the exe yourself

You need Windows and Python (with "Add to PATH" ticked).

1. Put `ARC_Pro.py`, `arc_logo.png`, `arc_icon.ico` and `build_exe.bat` in one folder.
2. Double-click `build_exe.bat`.
3. Your program is at `dist\ARC_Pro.exe`.

To run the built-in tests: `python ARC_Pro.py --selfcheck`

## Update check

The app reads `version.json` from this repo:

```json
{
  "version": "3.1.27",
  "changelog": ["What changed"],
  "download_url": "https://github.com/darkking120/arc-releases/releases/latest"
}
```

To publish an update, upload the new exe to a release, then change `version` and `changelog` in `version.json`. Every changelog line ends with a comma except the last one. GitHub can take a few minutes to show the new file.

## Changelog

### 3.1.27
- Amadeus exchange tickets whose `TWD/TAX` screen labels the taxes `PD01`, `PD02` ... now paste their taxes.

### 3.1.26
- Shorter tax count text in the table headers.

### 3.1.25
- The Tax Paid, Tax Used and Refund Taxes headers show how many taxes each holds.

### 3.1.24
- IT tickets whose fare line has the currency stuck to `IT` (`USDIT`, `PKRIT`) are recognised, so the basic fare is asked.

### 3.1.23
- On an IT ticket the app always asks for and confirms the basic fare, even if the ticket prints an `EQUIV` figure.

### 3.1.22
- Tax lists that wrap in the middle of a code, an amount or a `PD` prefix are read correctly.

### 3.1.21
- After pasting an Amadeus ticket with no taxes, a reminder to paste the `TWD/TAX` screen.

### 3.1.20
- Exchange tickets with `PD`-prefixed taxes read the right amount when a line breaks right after `PD2` (BA).

### 3.1.19
- IT tickets whose tax list breaks in the middle of a code or amount now read every tax.

### 3.1.18
- Amadeus IT tickets: the BSR rate is no longer read as the fare.
- The Amadeus TWD/TAX screen is checked against its TOTALTAX.

### 3.1.17
- IT fare tickets ask for the basic fare and confirm the total.

### 3.1.16
- *Download Update* always opens the GitHub releases page.

### 3.1.15
- The cents warning before automation no longer appears in PKR.

### 3.1.14
- Saved reports record the currency, and importing a report switches ARC to it.

### 3.1.13
- Exchange tickets with `PD`-prefixed XT taxes now read every tax.
- Pasted tickets are checked against the tax amounts printed on the ticket.

### 3.1.12
- USD added to the currency menu.
- CAD and USD show two decimals everywhere; PKR stays whole units.
- Pasting a ticket switches the app to the currency on its TOTAL line.
- Automation asks before running when amounts have cents.

### 3.1.11
- A digit-starting note line after the XT taxes is no longer read as a tax.

### 3.1.10
- XT tax list that wraps after a code ending in a digit (`M4`) is read correctly.

### 3.1.9
- Amadeus tax matching moved into one tested function (behaviour unchanged).

### 3.1.8
- Ticket paste warns when fare plus taxes do not equal the ticket TOTAL.
- Main window title shows the real version number.

### 3.1.7
- Program icon for the main window and all dialogs.
- Exe build package added.

## Credits

Developed by **Raza A. Butt**.
