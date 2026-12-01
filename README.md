# Assistant-Cluedo
A tool for playing the Cluedo board game. It tracks which cards each player holds and automatically deduces missing information, presenting the results in an easy-to-read grid.

## Technologies

- Python

## Features

- Records players' suspicions and who responded to them.
- Records cards you have been shown or have seen revealed.
- Deduces which cards each player holds, and which are in the envelope.
- Displays the results in a colour-coded grid.

## How To Use

### Install

You will need Python 3.12 or later and Git. No other packages are required.

1. Download the project:
   ```bash
   git clone https://github.com/BillysPublicGit/Assistant-Cluedo.git
   cd Assistant-Cluedo
   ```
   Alternatively, choose **Code > Download ZIP** on the GitHub page and extract the folder.
2. Run the program from inside the project folder:
   ```bash
   python main.py
   ```
   On macOS or Linux, use `python3 main.py` instead.

For the best display, use a terminal that supports colours and box-drawing characters, such as Windows Terminal.

### Use

1. Enter the number of players, then each name, starting with yourself and going clockwise.
2. Enter how many cards each player holds, then select the cards in your own hand.
3. Use the menu to print the grid, record a suspicion or record a card that was accidentally revealed.

In the grid, `Y` means a player holds the card, `N` means they do not, and a blank means it is not yet known. The `Env` column is the envelope. To close the program, press `Ctrl+C`.

## Media

### Screenshots

<img width="369" height="537" alt="Screenshot 2026-12-01 222749" src="https://github.com/user-attachments/assets/6d0b2831-2bf1-4e5c-94e3-675b013c2618" />


## License

This project is licensed under the MIT License.

See [LICENSE](LICENSE) for details.
