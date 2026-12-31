# Calibration Trivia

Calibration Trivia is an interactive web application that allows users to participate in calibration trivia in single-player or group sessions. It's designed to help people improve their calibration.

## Hosted At

https://calibrationtrivia.com

https://calibration-trivia.web.app/

## Features

- **Multiple Quiz Modes**:
  - Single Player: Take quizzes individually
  - Group Participant: Join group quiz sessions
  - Group Questioner: Create and manage group quiz sessions

- **Many Categories**: Users can select which categories to include

- **Confidence Scoring**: Users can indicate their confidence level for each answer, promoting self-reflection and metacognition

- **Real-time Group Sessions**: Participants can join live quiz sessions created by a questioner

- **Comprehensive Results**: Detailed feedback including correct answers, user performance, and confidence analysis

- **Firebase Integration**: Utilizes Firebase for real-time database functionality and user authentication

## How scoring works

Enter how likely you think your chosen answer is to be correct, from 25% to 100%. The results show three measures:

- **Correct answers** counts each right answer once, regardless of confidence.
- **Brier score** measures the average squared error of your predictions. Lower is better, with 0 for perfect predictions. At 75% confidence, a correct answer contributes `(1 − 0.75)² = 0.0625` and a wrong answer contributes `0.75² = 0.5625`.
- **Baseline score** rewards confidence in correct answers and penalizes confidence in wrong ones. Higher is better. The score averages `100 × log₂(2q)` over the quiz, where `q` is your confidence as a fraction if correct, or one minus that fraction if wrong.

| Confidence | Baseline points if correct | Baseline points if wrong |
| --- | ---: | ---: |
| 50% | 0 | 0 |
| 75% | 58.50 | −100 |
| 100% | 100 | −∞ |

The 25% minimum reflects the four choices. The baseline uses 50% as its zero point because it scores the prediction that your chosen answer is right or wrong. A single wrong answer at 100% gives the whole quiz a baseline score of negative infinity.

The calibration graph groups answers by confidence. If you regularly choose 75%, aim to get about three out of four of those answers right.

In group mode, the leaderboard also shows two ways to combine answers. **Majority** picks the answer with the most votes. **Weighted** picks the answer with the largest sum of confidence values.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Contact

If you have any questions, feel free to reach out to [julius.simonelli@gmail.com](mailto:julius.simonelli@gmail.com).
