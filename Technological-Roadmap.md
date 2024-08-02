This is an experimental document to demonstrate one possible path to the full development of the Sign Translate application.

### The Need

Deaf individuals face significant challenges in accessing essential services such as healthcare, legal support, or simple daily activities like watching TV or dining out. These challenges often stem from the lack of appropriate communication channels. While writing can help, it is not always practical. Service providers often lack familiarity with sign language, leading to miscommunication, frustration, and distress for deaf individuals. Some TV channels provide an interpreter for certain programs, allowing deaf individuals to enjoy the broadcast. However, this solution is relatively expensive and therefore limited in use.

### The Product

The product is a real-time translation platform from sign language to spoken language and vice versa, operating similarly to real-time language translators that facilitate conversations between two people speaking different languages. This will enable deaf individuals to communicate conveniently with hearing individuals. The product will work under daily conditions, promoting the inclusion of deaf individuals in the general population, overcoming communication difficulties, and integrating them into the social environment.

### Technological Innovation

The company leverages a sign language writing system (SignWriting) integrated into translation processes. The software, developed by Amit Moryossef during his doctoral work, includes translation from spoken language text to sign language text and vice versa, animation of written sign language using an avatar, and transcription of video to written sign language. The sign.mt website demonstrates this technology as an open-source project, handling several major spoken and sign languages.

Challenges such as reducing translation duration and ensuring accurate real-time operation are tackled by expanding the database and refining machine learning models. The company's approach, built on a robust academic foundation and extensive proprietary data, provides a competitive edge, making it difficult for new entrants to match its capabilities.


### Intellectual Property

The preliminary knowledge was created at Bar-Ilan University as part of academic research by Amit Moryossef and his research partners, with results available in open source and academic articles. The company's IP lies in its proprietary database and trained models. While most of the code and ideas are open source (on GitHub under the MIT license), the data collected and the models trained on this data are exclusively controlled by the company. This unique dataset will significantly enhance the translation models, forming the core of the company's competitive advantage.



# Development Roadmap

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

## Initial Development

The explicit goals for the initial development are the improvement of translation and transcription models using a large scale data transcription effort. 

| Task Name                                                              | Description                                                                                                                                       | Personnel                                                                                       | Equipment                                               |
|-----------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| Management of R&D | Overseeing and managing the R&D activities | CTO: 50% | None |
| Data Annotation and Refinement | Using a unique annotation system to create a large volume of annotated data, employing a linguist to train and oversee annotators, focusing on system needs. | Chief Tagger Linguist: 100%, Annotators hired/sourced after teaching program exists | None |
| Data Collection in Various Sign Languages | Setting up a studio to film high-quality translations into various sign languages and creating a comprehensive proprietary dataset. | Sign Language Interpreter: 100%, Recording Technician: 40% | Green Screen ($100), Computer Equipment ($6000), Video Cameras (3 cameras at $2000 each) |
| Development and Refinement of Machine Learning Models | Improving existing models by expanding layers, deepening the models, making architectural improvements, and retraining on a larger dataset. | NLP Researcher (CTO): 50%, Computer Vision Researcher: 50% | Cloud Computing Services (2 A100 processors, $5500 per month) |
| Adaptation of Models to Production Environment | Adapting and packaging trained models for production, making adjustments for running on end devices and in the cloud while ensuring efficiency. | Machine Learning Engineer: 50% | Cloud Computing Services ($1000/month) |
| Building a Platform for Business Customers | Developing a SaaS platform where business customers can register, pay, and use APIs under a subscription model, ensuring high traffic management. | Full Stack Engineer: 20% | Cloud Computing Services ($100/month) |
| Building an Application for End Users | Further developing a web and mobile application for sign language translation, ensuring it meets user needs and provides a seamless experience. | Full Stack Engineer: 80% | Domain ($40/year), Apple Store ($100/year), Google Store ($25/year), Cloud Services ($100/year) |

```mermaid
gantt
    title Year 1 R&D Tasks Timeline by Personnel
    dateFormat  YYYY-MM
    axisFormat  %Y-%m
    section CTO
    Management of R&D : 2025-01, 2025-12
    Development and Refinement of Machine Learning Models : 2025-01, 2025-12

    section NLP Res.
    Development and Refinement of Machine Learning Models : 2025-01, 2025-12
    section CV Res.
    Development and Refinement of Machine Learning Models : 2025-01, 2025-12
    section ML Engineer
    Adaptation of Models to Production Environment : 2025-01, 2025-12
    section Full Stack
    Building a Platform for Business Customers : 2025-01, 2025-12
    Building an Application for End Users : 2025-01, 2025-12
    
    section Technician
    Studio setup and maintainance : 2025-01, 2025-12
    section Interpreter
    Data Collection in Various Sign Languages : 2025-02, 2025-12
    

    section Linguist
    Curriculum & Annotation interfaces design :b1, 2025-01, 2025-05
    Teaching & Data Annotation Quality Assurance :after b1, 2025-03, 2025-12
    section Annotators
    Annotator 1 : 2025-03, 2025-12
    Annotator 2 : 2025-04, 2025-12
    Annotator 3 : 2025-05, 2025-12
    Annotator 4 : 2025-06, 2025-12
    Annotator 5 : 2025-07, 2025-12
    Annotator 6 : 2025-08, 2025-12
    Annotator 7 : 2025-09, 2025-12
    Annotator 8 : 2025-10, 2025-12
    Annotator 9 : 2025-11, 2025-12
```

Using the annotated data, which we expect to now be around 100,000 transcribed signs, with a high quality set of 10,000, we will be able to transcribe signs from arbitrary videos, including those published as sign language datasets (around 7000 hours, published by Google). We will also be able to animate arbitrary SignWriting, and using the "silver" transcribed data, translate up to 25 signed languages in an open domain in an authentic way.

We can finally transcribe arbitrary videos, and translate sign language videos in up to 25 languages, and no longer take the path through "Glosses", and can now translate directly to SignWriting, and animate it.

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
linkStyle 10 stroke:red;
linkStyle 0,3,5,7,8,9 stroke:green;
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
linkStyle 9,10,13 stroke:red;
linkStyle 12,17,18 stroke:orange;
```

</td>
</tr>
</table>

## Further Development

Next development steps would focus on getting away from the "single sign" level, and work directly on sentences, both in transcription and animation. This goes hand in hand with more data annotation, and synthetic data creation.

Also, here we would focus on tight integration and appearance of our components, meaning that we would focus on generating a better looking human, and possibly partner with transcription services/text-to-speech for the integration with spoken languages.

## Final Stages

In the final stages of our technological roadmap, we would like to be able to remove our dependence on two key technologies: Sentence segmentation and pose estimation. Either might prove difficult, but to get a glimpse of how it can be done:

For signed to spoken translation, we would like to have a real-time, infinite context, video to SignWriting transcription tool model, that can transcribe various appearances, and scenes. Working on videos directly removes the dependency on pose estimation, and reduces the possible error given from that step. Using the entire context possibly allows the model to transcribe better, given that it has the context of what is being transcribed. Repeated signs are often performed less accurately, and using context can help resolve confusion.

For spoken to signed translation, we would like to use a language model backbone by default, with large context sizes. That means we will no longer need the text normalization step, or sentence segmentation. This will allow more accurate translation over longer texts (paragraph and beyond). Furthermore, we would like to generate full length videos based on an appearance and a SignWriting string, without generating individual single signs or sentences. This will allow the model to learn how to morph the signs, as well as remove the need for pose estimation and possibly reduce generation errors. We would be able to use future large text-to-video models that are surely coming in the near future as our backbones, and control them with the SignWriting text.
We would possibly be able to use the audio signal as well, to match the prosody and tone of the spoken text.


<table>
<thead><tr><td>Signed to Spoken</td><td>Spoken to Signed</td></tr></thead>
<tr>
<td>

```mermaid
flowchart TD
    A0[Upload Sign Language Video] --> A3[Video]
    A1[Camera Sign Language Video] --> A3
    A3 --> D(<a href='https://github.com/sign-language-processing/transcription'>SignWriting Transcription</a>)
    A2[Language Selector] --> E(<a href='https://github.com/sign-language-processing/signbank-plus'>Spoken Language Text</a>)
    D --> E
    E --> F(Spoken Language Audio)
    E --> G(<a href='https://github.com/sign/translate/issues/19'>Share Translation</a>)
    A3 --> F

linkStyle default stroke:green;
linkStyle 7 stroke:lightgreen;
```

</td>
<td>

```mermaid
flowchart TD
    A0[Spoken Language Audio] --> A1(Spoken Language Text)
    A1[Spoken Language Text] --> B[<a href='https://github.com/sign/translate/issues/10'>Language Identification</a>]
    A0 & A1 & B --> D(<a href='https://github.com/sign-language-processing/signbank-plus'>SignWriting</a>)    
    D -.-> I(<a href='https://github.com/sign-language-processing/signwriting-illustration'>Illustration</a>)
    J --> K(Share Translation)
    D -.-> L(<a href='https://github.com/sign-language-processing/signwriting-description' title='Poor performance. Help wanted!'>Description</a>)
        D --> J(Video)

linkStyle default stroke:green;
linkStyle 2,4 stroke:lightgreen;
```

</td>
</tr>
</table>
