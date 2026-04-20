# Pitch Tracking Evaluation on the iKala Dataset

A comparative study of pitch tracking algorithms — CREPE, pYIN, and ACF — evaluated on the iKala singing voice dataset. This project measures Voiced Precision, Recall, Overall Accuracy, and pitch deviation across 252 audio clips.

## Project Structure

```
iKala/
├── Wavfile/
│   └── vocal/           # 252 mono vocal clips (44100 Hz, 30 s each)
├── PitchLabel/          # 252 ground-truth pitch annotations (.pv)
└── test/
    └── test.ipynb       # Main notebook
```

## Dataset

The **iKala dataset** contains pop music recordings with separated vocal and accompaniment channels.

| Property        | Value                          |
|-----------------|--------------------------------|
| Audio format    | WAV, 44100 Hz, mono (vocal)    |
| Clip length     | 30 seconds                     |
| Frame size      | 32 ms (1411 samples)           |
| Hop size        | 32 ms (non-overlapping)        |
| Frames per clip | 937                            |
| Label format    | MIDI pitch number per frame (0 = unvoiced) |
| Total clips     | 252                            |

## Algorithms

### ACF (Autocorrelation Function)
A baseline implementation using auto-correlation with RMS-based voice activity detection. Pure Python — approximately 1 minute per file.

### CREPE
[CREPE](https://github.com/marl/crepe) (Convolutional Representation for Pitch Estimation) is a deep-learning-based pitch tracker built on TensorFlow/Keras. We use a confidence threshold of 0.5 to separate voiced from unvoiced frames.

### pYIN
[pYIN](https://librosa.org/doc/main/generated/librosa.pyin.html) is a probabilistic extension of the YIN algorithm, included in librosa. It jointly estimates F0 and voice activity.

## Evaluation Metrics

| Metric             | Description                                                            |
|--------------------|------------------------------------------------------------------------|
| **Precision**      | Fraction of voiced predictions within ±0.5 semitones of ground truth   |
| **Recall**         | Fraction of ground-truth voiced frames correctly detected              |
| **Overall Accuracy** | Fraction of all frames (voiced + unvoiced) predicted correctly       |
| **Mean Deviation** | Average absolute pitch error in MIDI semitones                         |
| **Error Rate**     | Fraction of frames with pitch error > 1 semitone                       |

## Results (10-file preview)

| Metric          | CREPE  | pYIN   |
|-----------------|--------|--------|
| Precision       | 0.757  | 0.734  |
| Recall          | 0.878  | 0.840  |
| Overall Accuracy| 0.759  | 0.738  |
| Mean Deviation  | 11.83  | 11.72  |
| Error Rate      | 0.213  | 0.219  |

## Getting Started

### Prerequisites

```bash
pip install librosa numpy scipy crepe matplotlib
```

> CREPE requires TensorFlow, which will be installed automatically as a dependency.

### Usage

1. Open `iKala/test/test.ipynb` in Jupyter Notebook or JupyterLab.
2. Run all cells sequentially from top to bottom.
3. By default the evaluation runs on the first 10 files. To evaluate on all 252 clips, change:

```python
N_TEST = 10  # change to len(audio_files)
```

4. The final cell generates a bar chart (`comparison_result.png`) comparing CREPE and pYIN.

## References

- CREPE: Jong Wook Kim, Justin Salamon, Peter Li, Juan Pablo Bello. ["CREPE: A Convolutional Representation for Pitch Estimation."](https://arxiv.org/abs/1802.06182) ICASSP 2018.
- pYIN: Matthias Mauch, Simon Dixon. ["pYIN: A Fundamental Frequency Estimator Using Probabilistic Threshold Distributions."](https://ieeexplore.ieee.org/document/6854021) ICASSP 2014.
- iKala Dataset:takamizada

## License

This project is for educational purposes as part of a Computer Music course assignment.
