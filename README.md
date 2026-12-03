# Perceptron Drawboard

A small machine-learning playground: draw a digit (0-9) on a 16x16 grid, train a
perceptron on your drawings and let it recognize new ones. The perceptron is
implemented from scratch in TypeScript, without any ML library.

## How it works

- **Perceptron** (`src/perceptron/Perceptron.ts`): a single-layer perceptron with
  256 inputs (one per grid cell) and 10 outputs (one per digit), a step
  activation and the classic perceptron learning rule.
- **Train page** (`/train`): the app picks a random target digit, you draw it, and
  one click trains the perceptron on that sample. The learned weights can be
  saved as `perceptron_weights.json`.
- **Predict page** (`/predict`): load a saved weights file, draw a digit and see
  which digit the perceptron guesses.
- **Drawing board** (`src/sites/DrawingBoard.tsx`): the shared 16x16 canvas.

## Tech stack

React, TypeScript, React Router, file-saver, Create React App

## Run

```
npm install
npm start
```

Open http://localhost:3000.

## Notes

A single-layer perceptron can only separate linearly separable classes, so the
accuracy on hand-drawn digits is limited. The project is meant to show how the
learning rule works, not to compete with real models.
