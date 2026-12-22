# 16-bit 8086 Assembly Real-Time Memory Game

A 4x4 memory card game written in **8086 Assembly** for 16-bit real mode. The countdown keeps running while the game waits for a key, and the colored text interface is drawn with BIOS and DOS interrupts. The in-game text is in Turkish.

<img width='742' alt='Title screen' src='https://github.com/user-attachments/assets/27709ffa-24e4-49ee-8e09-0f6070b319c3' />

## How to Play

Find all 8 matching pairs before you run out of moves or time.

- You have **10 moves** and **60 seconds**. Opening two cards uses one move.
- A wrong match costs **5 seconds**, and both cards are turned face down again.
- Choose a card by pressing its position, `0` to `F`:

```text
0 1 2 3
4 5 6 7
8 9 A B
C D E F
```

- When the game ends, press `E` to play again or any other key to exit.

## Screenshots

| Game board | Matching pair |
|---|---|
| <img width='380' alt='Game board with all cards face down' src='https://github.com/user-attachments/assets/1e83aa9a-f52d-4453-921e-2cc5d03b5150' /> | <img width='380' alt='Two matching cards' src='https://github.com/user-attachments/assets/a2e8ddb9-83cb-4a4f-ac5f-ec7c0f78e9b7' /> |

| Wrong match | Winning the game |
|---|---|
| <img width='380' alt='Wrong match with a 5 second penalty' src='https://github.com/user-attachments/assets/07f8b864-68d3-412c-83f9-cb67e5ac33c1' /> | <img width='380' alt='All pairs found' src='https://github.com/user-attachments/assets/dac7865b-bd6d-4eda-905e-4df88e06ce4d' /> |

## How to Run

1. Open `memory_game.asm` in **Emu8086**.
2. Click **Emulate**.
3. Click **Run** and press any key on the title screen to start.

## Technical Specifications

- **Architecture:** x86 16-bit real mode
- **Language:** 8086 Assembly with MASM-style syntax
- **Memory model:** `.MODEL SMALL` (separate code and data segments)
- **Display:** 80x25 color text mode (`03h`), set with BIOS `INT 10H`

## How It Works

### Timer and keyboard polling (`KARAKTER_OKU`)

The game updates the countdown while it waits for a card choice, without blocking on input:

1. `INT 16H / AH=01H` checks whether a key is waiting in the keyboard buffer.
2. If there is no key, `INT 21H / AH=2CH` reads the system time, with the seconds in `DH`.
3. When the second changes, the game moves the cursor to the timer, rewrites only those two digits and restores the cursor position. This avoids redrawing the whole screen.

### Colored text (`PRINT_STR_RENKLI`)

BIOS service `INT 10H / AH=09H` writes each character with a color attribute byte:

| Attribute | Color | Used for |
|---|---|---|
| `79H` | Light blue on light gray | Face-down cards |
| `0AH` | Light green | Open cards and success messages |
| `0CH` | Light red | Errors, penalties and the timer below 10 seconds |

### Card selection (`INDEKSE_CEVIR`)

The pressed key is converted from ASCII to an array index from 0 to 15 by subtracting 48 for `0-9`, 55 for `A-F` or 87 for `a-f`. Other keys are rejected.

## Known Limitations

- The card layout is fixed, so the cards are in the same positions in every game.
- The timer pauses on the "press any key" screen after each move.

## Documentation

For implementation details, read the [Project Report](Project_Report.pdf) (in Turkish).
