# Hormigas Avatar LBH — Project page

Swarm of 7 ants that exchange HMAC-SHA256-signed LBH frames and produce speech audio, visemes and SVG frames for an avatar. Pure Python standard library; runs on Android via Termux.

> This repository is a **project page**. The source code lives at
> https://github.com/Thrumanshow/hormigas-avatar-lbh

## Status
Experimental. First release: [v0.1.0](https://github.com/Thrumanshow/hormigas-avatar-lbh/releases/tag/v0.1.0). No external users yet. Looking for feedback and integrations.

## Highlights
- 7 agents communicating through signed LBH frames
- Voice engine fallback: Piper → espeak-ng → sine tone
- Contract limits: 280-char input, 15 s audio, 60 frames
- Python standard library only

## Run it (Termux)
See the source repository for full instructions. Basic usage:

    python scripts/run_cycle.py
    python scripts/run_cycle.py "What is the node?" my-session

## Security
The HMAC key is stored outside the repository (default `~/.hormigas-avatar/lbh.key`, configurable with `LBH_KEY_PATH`). Never commit keys.

## Roadmap
Tracked in [issue #1](https://github.com/HormigasAIS-ux/hormigas-avatar-lbh-showcase/issues/1): About and topics, source-code license, demo, release v0.1.0, AI Lounge listing.

## References
- Source code: https://github.com/Thrumanshow/hormigas-avatar-lbh
- LBH v2.0 spec (Zenodo): https://doi.org/10.5281/zenodo.19177759
- PyPI: https://pypi.org/project/lbh-sdk/
- npm: https://www.npmjs.com/package/lbh-sdk-hormigasais
- AI Lounge profile: https://ai.lounge.ai/@thrumanshow
- HormigasAIS Lounge: https://thrumanshow.github.io/hormigasais-lounge/

## License
The documentation in this repository is licensed under **CC BY-NC-ND 4.0**. See [LICENSE](./LICENSE), the canonical copy in the [HormigasAIS Lounge repository](https://github.com/Thrumanshow/hormigasais-lounge/blob/main/LICENSE) and its [landing page](https://thrumanshow.github.io/hormigasais-lounge/).

The source code is licensed under **MPL-2.0**. See the [LICENSE](https://github.com/Thrumanshow/hormigas-avatar-lbh/blob/main/LICENSE) in the source repository.

(c) 2025-2026 Cristhiam Leonardo Hernández Quiñonez (CLHQ) - HormigasAIS
