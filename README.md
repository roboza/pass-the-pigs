<p align="center"><img src="logo.webp" alt="Pass the Pigs scorer" width="480"></p>

# Pass the Pigs scorer

A tap-to-score scoreboard for the Pass the Pigs dice game, built to fit on one phone screen.

**Live:** https://roboza.github.io/pass-the-pigs/

## How to use
1. Add the players, use the ▲ ▼ arrows to set the playing order, and set the target score (default 100).
2. After each throw, tap where Pig 1 landed, then where Pig 2 landed. The roll is scored automatically.
3. Tap **Bank** to keep your turn points, **Makin' Bacon** if the pigs touched, or **Forfeit** to skip the turn (turn points are lost).
4. **Undo** reverses the last action. The game is saved in the browser, so a reload carries on.

## Scoring
| Roll | Points |
|---|---|
| Sider (both pigs on the same side) | 1 |
| Pig Out (one dot up, one dot down) | lose turn points |
| Razorback / Trotter | 5 (double 20) |
| Snouter | 10 (double 40) |
| Leaning Jowler | 15 (double 60) |
| Mixed combo | add both pigs |
| Makin' Bacon (pigs touching) | game score back to zero |

It's a single self-contained `index.html` with no build step. Pig artwork is generated and embedded in the page.

## Credits
Pass the Pigs® was created by David Moffat and first published in 1977 as *Pig Mania*. It is a registered trademark of Winning Moves Inc. This is an unofficial, fan-made scoring aid and is not affiliated with or endorsed by Winning Moves. To play, you'll need the real game.

## Support
If you find this useful, you can [buy me a coffee](https://buymeacoffee.com/roboza) ☕

## License
The code in this repository is released under the [MIT License](LICENSE). The licence covers this project's code and artwork only. It doesn't grant any rights to the Pass the Pigs name or trademark.
