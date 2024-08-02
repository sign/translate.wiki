This is an experimental document to demonstrate one possible path to the full development of the Sign Translate application.

### The Need

Deaf individuals face significant challenges in accessing essential services such as healthcare, legal support, or simple daily activities like watching TV or dining out. The root of these challenges often lies in the lack of appropriate communication channels. While writing can help, it is not always practical. Service providers often lack familiarity with sign language, leading to miscommunication, frustration, and distress for the deaf individuals. On some TV channels, an interpreter appears in the corner of the screen for certain programs, allowing deaf individuals to enjoy the broadcast. However, this solution is relatively expensive, so its use is limited and often lacking in most programs.

### The Product

The product is a real-time translation platform from sign language to spoken language and vice versa, operating similarly to real-time language translators that allow conversation between two people speaking different languages. This will enable deaf individuals to communicate with hearing individuals conveniently for both parties. The product will work under daily conditions, facilitating the inclusion of deaf individuals in the general population, overcoming communication difficulties, and integrating into the social environment.



# Development Roadmap

Guiding principles: at sign.mt, our code is open sourced.
Our IP, and where we aim to end up, is the collection of vast amounts of annotated data using SignWriting.


## Current State

After doing much research in the field, we currently are at this state of the technology as implemented in this application.

At [Sign Tube](https://tube.sign.mt/) we have collected data from various datasets, including:
- about 9,500 instances of signs with transcribed SignWriting of various quality (from [Sign2MINT](https://tube.sign.mt/c/1aGEJfRxDqdpIbOnjU5i5X0quYu2) and [Signsuisse](https://tube.sign.mt/c/ndHslReGkGSJMHxAoSkBeLfjbfU2)).
- about 60,000 instances of fingerspelled signs transcribed heuristically (from [ChicagoFSWild](https://tube.sign.mt/c/XmG6KSL6UtegTs4BTxHozDU9HJf2)).
- Other instances of signs parallel to spoken language words or sentences.

<table>
<thead><tr><td>Signed to Spoken</td><td>Spoken to Signed</td></tr></thead>
<tr>
<td>

```mermaid
flowchart TD
    A0[Upload Sign Language Video] --> A3[Video]
    A1[Camera Sign Language Video] --> A3
    A3 --> B(Pose Estimation)
    B --> C(<a href='https://github.com/sign-language-processing/segmentation'>Segmentation</a>)
    C & B --> D(<a href='https://github.com/sign-language-processing/transcription'>SignWriting Transcription</a>)
    A2[Language Selector] --> E(<a href='https://github.com/sign-language-processing/signbank-plus'>Spoken Language Text</a>)
    D --> E
    E --> F(Spoken Language Audio)
    E --> G(<a href='https://github.com/sign/translate/issues/19'>Share Translation</a>)
    C -.-> H(Sign Image)
    

linkStyle 1,2 stroke:orange;
linkStyle 4,5,6 stroke:lightgreen;
linkStyle 3,5,7,10 stroke:red;
linkStyle 0,8,9 stroke:green;
```

</td>
<td>

```mermaid
flowchart TD
    A0[Spoken Language Audio] --> A1(Spoken Language Text)
    A1[Spoken Language Text] --> B[<a href='https://github.com/sign/translate/issues/10'>Language Identification</a>]
    A1 --> C(<a href='https://github.com/sign/translate/tree/master/functions/src/text-normalization'>Normalized Text</a>)
    B --> C
    C & B --> Q(<a href='https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter'>Sentence Splitter</a>)
    Q & B --> D(<a href='https://github.com/sign-language-processing/signbank-plus'>SignWriting</a>)    
    C -.-> M(<a href='https://github.com/ZurichNLP/spoken-to-signed-translation' title='We would like to move away from glosses'>Glosses</a>)
    M -.-> E
    D --> E(<a href='https://github.com/sign-language-processing/signwriting-animation'>Pose Sequence</a>)
    D -.-> I(<a href='https://github.com/sign-language-processing/signwriting-illustration'>Illustration</a>)
    N --> H(<a href='https://github.com/sign/translate/issues/68'>3D Avatar</a>)
    N --> G(<a href='https://github.com/sign-language-processing/pose'>Skeleton Viewer</a>)
    N --> F(<a href='https://github.com/sign-language-processing/pose-to-video' title='Help wanted!'>Human GAN</a>)
    H & G & F --> J(Video)
    J --> K(Share Translation)
    D -.-> L(<a href='https://github.com/sign-language-processing/signwriting-description' title='Poor performance. Help wanted!'>Description</a>)
    O --> N(<a href='https://github.com/sign-language-processing/fluent-pose-synthesis' title='Currently skipped. Help Wanted!'>Fluent Pose Sequence</a>)
    E --> O(<a href='https://github.com/sign-language-processing/pose-anonymization'>Pose Appearance Transfer</a>)

linkStyle default stroke:green;
linkStyle 3,5,7 stroke:lightgreen;
linkStyle 10,11,12,15 stroke:red;
linkStyle 8,9,14,19,20 stroke:orange;
```

</td>
</tr>
</table>

After focusing mainly on the natural language processing development of the system, the main challenge at the moment is the computer vision side (as in, [video to SignWriting transcription](https://github.com/sign-language-processing/signwriting-transcription), and [SignWriting to video animation](https://github.com/sign-language-processing/signwriting-animation)). That's where the next stages of developments should focus, but they are hindered by the lack of transcribed SignWriting data.

