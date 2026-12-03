# Finding the Same Point Again

An interactive demo for NYU Tandon’s Robot Perception Creative-2 project, by Yonghyeon Shin and Hengchu Ye.

[Open the interactive demo](https://yonghyeon96.github.io/robot-perception-creative2/)

When a sticker disappears behind an obstacle, how can a robot tell whether it has found the same point again? This demo follows the consequences of a tracking decision all the way to a horizontal box-alignment command.

## Try it

1. Select **Play walkthrough** to see two trackers follow a blue knight on a physical tag. The white cross marks an automatically detected emblem. The right-hand tracker also uses emblem and tag cues during re-detection.
2. Under **Try the occlusion experiment**, choose **Occlusion + similar sticker**. Here both trackers use the same synthetic frames and the same Lucas–Kanade implementation. The right-hand tracker searches for the original 11×11 patch when local tracking fails.
3. Select **Strict (550)** and jump to point reappearance. Advance two frames, then switch to **Permissive (950)** at the same frame. Watch which sticker the green circle follows and which direction the controller requests.
4. Reveal the results to compare accuracy over all visible frames with recovery after occlusion. A missing estimate makes the controller hold. A confident match to the wrong sticker can reverse the requested direction.

The blue line marks the alignment goal. Commands are previews on a fixed replay. The synthetic ground truth is used for initialization, annotations and evaluation.

## Course and research context

- **Lucas–Kanade optical flow** supplies the local motion estimate between consecutive frames.
- **RoboTAP** shows how tracked points can guide manipulation through visual servoing. The original system uses TAPIR. [RoboTAP project](https://robotap.github.io/)
- **TAPNext++** motivates evaluating re-detection separately. The demo measures the delay until a correct estimate after reappearance using a 3-pixel tolerance. [TAPNext++ project](https://tap-next-plus-plus.github.io/)

## Run locally

Download `index.html` and open it in a modern desktop browser. The page includes the walkthrough media and the JavaScript experiment. The first walkthrough playback prepares the video frames, narration and tracking overlays locally.
