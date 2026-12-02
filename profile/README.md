# Hinase Toki 히나세 토키 ヒナセ トキ

Japanese singing voice built on DiffSinger, trained on one singer's own recordings.

[![アスノヨゾラ哨戒班 cover](https://i.ytimg.com/vi/GgkdASgk6v4/hqdefault.jpg)](https://www.youtube.com/watch?v=GgkdASgk6v4)

[アスノヨゾラ哨戒班 (내일 밤하늘의 초계반) cover](https://www.youtube.com/watch?v=GgkdASgk6v4) · [YouTube @hinasetoki](https://www.youtube.com/@hinasetoki)

- Acoustic and variance models: DiffSinger, exported to ONNX
- Input: MIDI + kana lyrics → note score → vocal → mix
- Runs on CPU; vocoder on CoreML on Apple silicon
