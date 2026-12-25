# gesture-replay

Test gesture recognition code without a camera.

> **Status: early design.** There is nothing to install yet. This page describes what I am building.

## The problem

I built [a game controller that reads thumb gestures from a webcam](https://github.com/MateoNeiraCastillo/air-gesture-controller). Every time I changed the code, I had to play again to see if it had improved. No two games are the same, so I could not tell whether the change helped or I had just moved my hands differently.

Recording real games and replaying them on each new version fixed that. In one recorded game, accidental presses went from 28 to 14 and every real press was still caught.

That code only works for my controller. This library will do the same for any project that uses MediaPipe landmarks.

## Plan

- [ ] Record a session of hand landmarks to a file
- [ ] Replay it in a normal test, with no camera
- [ ] Measure false positives, stuck holds and latency
- [ ] Compare two versions of the code on the same recording

## Ideas and problems

Do you test gesture code in some other way? [Open an issue](https://github.com/MateoNeiraCastillo/gesture-replay/issues) and tell me how.

## License

[MIT](LICENSE)
