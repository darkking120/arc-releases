# ARC: Airline Refund Calculator

A Python desktop application suite that automates airline refund and reissue/exchange calculations and GDS data entry for travel agency ticketing teams.

Built by **Raza A. Butt**  

## Features

- **Refund calculation:** enter fare and taxes paid and used, plus the cancellation fee, and get the refund per tax and in total.
- **Paste a ticket:** paste a Galileo ticket and ARC fills in the fare and taxes, including the XT breakdown and exchange tickets.
- **Total check:** after a paste, ARC compares what it read with the ticket's own totals and warns you if a tax looks missing.
- **Amadeus automation (TRFT):** reads the TRFT screen and sends the TRFU commands to keep, adjust or remove each tax.
- **Galileo automation (TRNE / TRNTAX):** reads the Galileo screens and types the refund commands.
- **Currencies:** PKR (whole units), CAD and USD (with cents).
- **Reports:** save a refund report as text and import it again later.
- **Updates:** *Check for Updates* tells you when a newer version is out.

## Using ARC

1. Choose the currency.
2. Enter the fare, or use the paste button to read a ticket.
3. Check the taxes paid and used, and enter the cancellation fee.
4. Read the refund summary, or open the Amadeus or Galileo automation to send the commands

## Supported GDS

Amadeus, Galileo / Travelport Smartpoint

## Installation

```bash
git clone <your-repo-url>
cd <repo-folder>
pip install -r requirements.txt
python main.py
```

> Windows is required for GDS automation (`win32gui`).

## Related Tools

- Landing page: https://arc.freedev.app

## Roadmap
- Auto-update mechanism


## Author

**Raza A. Butt**
Airline ticketing and GDS specialist, Lahore, Pakistan

## License

Proprietary. Developed for HOME WORD . All rights reserved.
