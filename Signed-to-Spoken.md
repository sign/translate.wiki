```mermaid
flowchart TD
    A0[Upload Sign Language Video] --> B(Pose Estimation)
    A1[Camera Sign Language Video] --> B
    B --> C(<a href='https://github.com/sign-language-processing/segmentation'>Segmentation</a>)
    C & B --> D(<a href='https://github.com/sign-language-processing/transcription'>SignWriting Transcription</a>)
    A2[Language Selector] --> E(<a href='https://github.com/sign-language-processing/signbank-plus'>Spoken Language Text</a>)
    D --> E
    E --> F(Spoken Language Audio)
    E --> G(<a href='https://github.com/sign/translate/issues/19'>Share Translation</a>)
    C -.-> H(Sign Image)
    

linkStyle 0,1 stroke:orange;
linkStyle 3,4,5 stroke:lightgreen;
linkStyle 2,4,6,9 stroke:red;
linkStyle 7,8 stroke:green;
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