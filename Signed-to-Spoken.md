```mermaid
flowchart TD
    A0[Upload Sign Language Video] --> B(Pose Estimation)
    A1[Camera Sign Language Video] --> B
    B --> C(<a href='https://github.com/sign-language-processing/segmentation'>Segmentation</a>)
    C & B --> P{ }
    A2[Language Selector] --> Q{ }
    P --> D(<a href='https://github.com/sign-language-processing/transcription'>SignWriting Transcription</a>)
    D --> Q
    Q --> E(<a href='https://github.com/sign-language-processing/signbank-plus'>Spoken Language Text</a>)
    E --> F(Spoken Language Audio)
    E --> G(<a href='https://github.com/sign/translate/issues/19'>Share Translation</a>)
    C --> H(Sign Image)
    
    %% C --> H(Glosses)
    %% A2 --> H

linkStyle 0,1 stroke:orange;
linkStyle 3,4,5,7 stroke:lightgreen;
linkStyle 2,6,8,11 stroke:red;
linkStyle 9,10 stroke:green;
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