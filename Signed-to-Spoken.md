Signed-to-spoken language translation

```
┌──────────────────────────┐                                                        ┌────────────────────┐
│Upload Sign Language Video│                                              ┌────────►│Spoken Language Text│
└──────────┬───────────────┘                                              │         └──────────┬─────────┘
           │                                                              │                    │
           │          ┌───────────────┐       ┌────────────┐       ┌──────┴────┐               │
           ├─────────►│Pose Estimation├──────►│Segmentation├──────►│SignWriting│               │
           │          └───────────────┘       └────────────┘       └───────────┘               │
           │                                                                                   ▼
┌──────────┴────────────────┐                                                       ┌─────────────────────┐
│Camera Sign Language Video │                                                       │Spoken Language Audio│
└───────────────────────────┘                                                       └─────────────────────┘
```

- Camera / File upload video inputs
- SignWriting hand shape and [orientation](https://github.com/sign/translate/issues/1) estimation
- SignWriting facial features estimation
- [Signed Language identification (Detect Language)](https://github.com/sign/translate/issues/21)
- [Segmentation](https://github.com/sign/translate/issues/72)
- [Tokenization]() - **TODO CREATE ISSUE**
- [SignWriting to spoken language translation](https://github.com/sign/translate/issues/18)
- Text-to-speech
- [Copy / share translation](https://github.com/sign/translate/issues/19)