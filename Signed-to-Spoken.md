```mermaid
flowchart TD
    A0[Upload Sign Language Video] --> B(Pose Estimation)
    A1[Camera Sign Language Video] --> B(Pose Estimation)
    B --> C(Segmentation)
    C --> D(SignWriting Transcription)
    B --> D
    D --> E(Spoken Language Text)
    A2[Language Selector] --> E
    E --> F(Spoken Language Audio)
    E --> G(Share Translation)
    C --> H(Sign Image)
    
    %% C --> H(Glosses)
    %% A2 --> H

linkStyle 0,1 stroke:orange;
linkStyle 2,3,4,5,6,8,9 stroke:red;
linkStyle 7 stroke:green;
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