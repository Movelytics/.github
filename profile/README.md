# Movelytics

We build [PoseTracker](https://www.posetracker.com), a real-time pose estimation SDK and API for fitness, wellness and rehab apps. It runs on-device, with no cloud, and is made for React Native, iOS, Android and web.

- **Keypoints are free**, with no API key: 17 body keypoints per frame, computed on the device.
- **The engine** on top counts repetitions, scores form and guides the user into the frame. It needs an API key and has a free plan.

## SDKs

| Platform | Repository | npm |
| --- | --- | --- |
| React Native (offline) | [react-native-pose-estimation](https://github.com/Movelytics/react-native-pose-estimation) | `@pose-tracker/react-native-pose-estimation` |
| React Native (light) | [react-native-pose-estimation-light](https://github.com/Movelytics/react-native-pose-estimation-light) | `@pose-tracker/react-native-pose-estimation-light` |
| Web (vanilla JS) | [pose-estimation-web](https://github.com/Movelytics/pose-estimation-web) | `@pose-tracker/pose-estimation-web` |
| Web (React) | [pose-estimation-web-react](https://github.com/Movelytics/pose-estimation-web-react) | `@pose-tracker/pose-estimation-web-react` |

## Examples

- [React Native demo (Expo Go)](https://github.com/Movelytics/react-native-pose-estimation-demo)
- [HTML / JavaScript](https://github.com/Movelytics/PoseTracker-Example-HTML-JS)
- [SwiftUI](https://github.com/Movelytics/PoseTracker-Example-SwiftUI)
- [Android Kotlin](https://github.com/Movelytics/PoseTracker-Example-Android-Kotlin)
- [Flutter](https://github.com/Movelytics/PoseTracker-Example-Flutter)
- [Prompts for AI coding agents](https://github.com/Movelytics/posetracker-llm-prompts)

## Links

- Website: [posetracker.com](https://www.posetracker.com)
- Documentation: [docs.posetracker.com](https://docs.posetracker.com)
- Company: [movelytics.fr](https://www.movelytics.fr)

## PoseTrackerNet

PoseTrackerNet is our own pose estimation model, released on December 1, 2026: 39 keypoints including the feet, the trunk and the neck, made for the CPU of everyday phones. Model page: https://www.posetracker.com/model - Repository: https://github.com/Movelytics/posetrackernet - Model card: https://huggingface.co/posetracker/posetrackernet
