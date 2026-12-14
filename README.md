# vidact: does action-free video help a video-action policy?

Project site for a LIBERO-Goal study of a video-model → inverse-dynamics robot policy trained with only 3 or 10 labelled demos per task plus up to 72 tasks of action-free video.

**Live site:** https://felixw1020.github.io/vidact-site/

- Closed loop: the video policy reaches 8.5% where behaviour cloning reaches 84.5% (10 demos, 200 episodes each).
- The failure is at the first move, where the video model barely uses the instruction. Letting BC make the first 16 steps lifts it to 48%.
- A training-side fix (episode-start oversampling + classifier-free guidance) takes it to 19.5%.
- Action-free video lowers the video model's loss but does not improve the actions.

This repository holds only the static site (`index.html` and `img/`). The study's code is in a separate private repository.
