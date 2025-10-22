# CHIP-8 Emulator - How to Run

## ✅ Build Complete!

The emulator has been successfully compiled!

## 🎮 Running Games

### From the build directory:
```bash
cd build
./chip8.exe ../roms/GAME_NAME
```

### Available Games:
- **INVADERS** - Space Invaders clone
- **PONG** - Classic Pong game
- **TETRIS** - Tetris game
- **BRIX** - Breakout-style game
- **MAZE** - Maze generator
- **TANK** - Tank game
- **UFO** - UFO game
- **BLITZ** - Blitz game
- **MISSILE** - Missile command
- **15PUZZLE** - 15 Puzzle game
- And many more!

## 🎮 Controls

CHIP-8 uses a 16-key hexadecimal keypad:
```
Original CHIP-8:    Keyboard Mapping:
1 2 3 C             1 2 3 4
4 5 6 D      →      Q W E R
7 8 9 E             A S D F
A 0 B F             Z X C V
```

### Common Game Controls:
- **PONG**: 1/Q (left paddle), 4/R (right paddle)
- **Most games**: Use the mapped keys above
- **Exit**: Close the window

## 🔧 Rebuilding

If you make changes to the source code:
```bash
cd build
mingw32-make
```

## 📝 Notes
- The `SDL2.dll` file must be in the same directory as `chip8.exe`
- ROMs are located in the `roms/` directory
- All 23 ROMs are public domain games

Enjoy! 🎉
