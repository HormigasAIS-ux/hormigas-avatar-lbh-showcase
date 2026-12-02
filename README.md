# Hormigas Avatar LBH — Project page

Swarm of 7 ants that talk through HMAC-SHA256-signed LBH frames and produce speech audio, visemes and SVG frames for an avatar. Pure Python standard library; runs on Android via Termux.

## Status
Experimental. No releases and no external users yet. Looking for feedback and integrations.

## Highlights
- 7 agents exchanging signed LBH frames
- Voice: Piper → espeak-ng → sine-tone fallback
- Limits: 280-char input, 15 s audio, 60 frames
- HMAC key stored outside the repository

## Source and references
- Source code: https://github.com/Thrumanshow/hormigas-avatar-lbh
- LBH v2.0 spec (Zenodo): https://doi.org/10.5281/zenodo.19177759
- PyPI: https://pypi.org/project/lbh-sdk/
- npm: https://www.npmjs.com/package/lbh-sdk-hormigasais
- Profile: https://ai.lounge.ai/@thrumanshow

## License
The documentation on this page is under CC BY-NC-ND 4.0 (see [LICENSE](./LICENSE)). Licensing of the source code is handled separately in the source repository.
